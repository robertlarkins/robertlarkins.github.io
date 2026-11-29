---
layout: post
title: "Writing Four-Layer Acceptance Tests in React"
date: 2026-11-27
categories: ['software engineering']
tags: ['testing', 'acceptance tests', 'react', 'playwright', 'typescript', 'ai-written']
---

Acceptance tests that drive a React app through the browser tend to fill up with selectors, URLs and clicks, so every UI change breaks tests that have nothing to do with the change. Dave Farley's four-layer model fixes this by separating _what_ the system should do from _how_ a test talks to it. This post applies the model to a React app using [Playwright](https://playwright.dev/) and TypeScript. The key point: only one layer knows about the UI, so a redesign changes one file and leaves the test cases untouched.

The examples assume a React front end served by a dev server (eg: Vite on port 5173) and a backend with a JSON API. Component testing with React Testing Library is covered only briefly, at the end.

## The Four Layers

An _acceptance test_ checks that the deployed system meets a requirement, from the point of view of a user. Farley calls these tests _executable specifications_, because each one states a requirement in a form a machine can check. The four-layer model splits each test into the following layers:

1. **Test cases** - State _what_ the system should do, in domain language.
1. **Domain-specific language (DSL)** - A set of reusable domain steps. The DSL handles aliasing, defaults and test context.
1. **Protocol drivers** - Know _how_ to talk to the system, eg: through the UI or an API.
1. **System under test (SUT)** - The real app, ideally deployed in a production-like environment.

A front end needs one addition to the model: the DSL uses **two drivers**. A UI driver performs user actions, and an API driver sets up test data. Stocking a product through the API takes one HTTP request; clicking through admin screens to do the same adds seconds to every test and tests nothing the test case cares about.

## Layer 1: Test Cases

Each test case reads as a requirement: given some stock and a customer, placing an order produces a given outcome. The test cases contain no selectors, URLs or clicks, only domain language:

```ts
// acceptance/specs/placeOrder.spec.ts
import { test } from '../fixtures';

test('accepts an order for an available product', async ({ ordering }) => {
  await ordering.productInStock('book', { quantity: 10 });
  await ordering.loginAs('alice');

  await ordering.placeOrder({ product: 'book', quantity: 2 });

  await ordering.confirmOrderAccepted({ product: 'book' });
});

test('rejects an order when stock is insufficient', async ({ ordering }) => {
  await ordering.productInStock('book', { quantity: 1 });
  await ordering.loginAs('alice');

  await ordering.placeOrder({ product: 'book', quantity: 5 });

  await ordering.confirmOrderRejected({ reason: 'InsufficientStock' });
});
```

## Layer 2: Domain-Specific Language

The `OrderingDsl` class turns each domain step into calls on the drivers. It also does three jobs that keep the test cases short:

- **Aliasing** - Appends a per-run Id to every name, so `alice` becomes `alice-3f9a1c2b`. Parallel tests against a shared environment therefore never collide.
- **Defaults** - Supplies values the test case does not care about, such as a price of `9.99` or a country of `GB`.
- **Context** - Remembers the aliases it has issued, so later steps refer to the same product or customer.

```ts
// acceptance/dsl/OrderingDsl.ts
import type { ShopUiDriver, SetupDriver } from '../drivers/types';

export type RejectionReason = 'InsufficientStock' | 'ProductDiscontinued';

export class OrderingDsl {
  private aliases = new Map<string, string>();
  private runId = crypto.randomUUID().slice(0, 8);

  constructor(private ui: ShopUiDriver, private setup: SetupDriver) {}

  // "alice" -> "alice-3f9a1c2b", so parallel tests never collide
  private alias(name: string) {
    if (!this.aliases.has(name)) this.aliases.set(name, `${name}-${this.runId}`);
    return this.aliases.get(name)!;
  }

  async productInStock(product: string, { quantity = 100, price = 9.99 } = {}) {
    await this.setup.addProduct(this.alias(product), quantity, price);
  }

  async loginAs(customer: string, { country = 'GB' } = {}) {
    const name = this.alias(customer);
    await this.setup.registerCustomer(name, country);
    await this.ui.login(name);
  }

  async placeOrder({ product, quantity = 1 }: { product: string; quantity?: number }) {
    await this.ui.placeOrder(this.alias(product), quantity);
  }

  async confirmOrderAccepted({ product }: { product: string }) {
    await this.ui.assertOrderAccepted(this.alias(product));
  }

  async confirmOrderRejected({ reason }: { reason: RejectionReason }) {
    await this.ui.assertOrderRejected(reason);
  }
}
```

A [Playwright _fixture_](https://playwright.dev/docs/test-fixtures) wires the DSL to the drivers. The fixture builds a fresh `OrderingDsl` for each test, so each test gets its own run Id and alias map:

```ts
// acceptance/fixtures.ts
import { test as base } from '@playwright/test';
import { OrderingDsl } from './dsl/OrderingDsl';
import { PlaywrightShopDriver } from './drivers/PlaywrightShopDriver';
import { HttpSetupDriver } from './drivers/HttpSetupDriver';

export const test = base.extend<{ ordering: OrderingDsl }>({
  ordering: async ({ page, request }, use) => {
    await use(new OrderingDsl(new PlaywrightShopDriver(page), new HttpSetupDriver(request)));
  },
});
```

## Layer 3: Protocol Drivers

Two interfaces define what the DSL needs from the system. `ShopUiDriver` covers the behaviour under test, and `SetupDriver` covers test data:

```ts
// acceptance/drivers/types.ts
import type { RejectionReason } from '../dsl/OrderingDsl';

export interface ShopUiDriver {
  login(username: string): Promise<void>;
  placeOrder(sku: string, quantity: number): Promise<void>;
  assertOrderAccepted(sku: string): Promise<void>;
  assertOrderRejected(reason: RejectionReason): Promise<void>;
}

export interface SetupDriver {
  addProduct(sku: string, stock: number, price: number): Promise<void>;
  registerCustomer(name: string, country: string): Promise<void>;
}
```

### UI Driver

`PlaywrightShopDriver` is the only class that knows about routes, labels, buttons and on-screen text. It also maps each `RejectionReason` to the message the app displays, so the test cases never contain UI copy:

```ts
// acceptance/drivers/PlaywrightShopDriver.ts
import { expect, type Page } from '@playwright/test';
import type { ShopUiDriver } from './types';
import type { RejectionReason } from '../dsl/OrderingDsl';

const rejectionMessages: Record<RejectionReason, RegExp> = {
  InsufficientStock: /not enough stock/i,
  ProductDiscontinued: /no longer available/i,
};

export class PlaywrightShopDriver implements ShopUiDriver {
  constructor(private page: Page) {}

  async login(username: string) {
    await this.page.goto('/login');
    await this.page.getByLabel('Username').fill(username);
    await this.page.getByRole('button', { name: 'Sign in' }).click();
    await expect(this.page.getByText(`Signed in as ${username}`)).toBeVisible();
  }

  async placeOrder(sku: string, quantity: number) {
    await this.page.goto(`/products/${sku}`);
    await this.page.getByLabel('Quantity').fill(String(quantity));
    await this.page.getByRole('button', { name: 'Place order' }).click();
  }

  async assertOrderAccepted(sku: string) {
    const status = this.page.getByRole('status');
    await expect(status).toContainText(/order confirmed/i);
    await expect(status).toContainText(sku);
  }

  async assertOrderRejected(reason: RejectionReason) {
    await expect(this.page.getByRole('alert')).toContainText(rejectionMessages[reason]);
  }
}
```

The driver finds elements with [accessible locators](https://playwright.dev/docs/locators) (`getByRole`, `getByLabel`) rather than CSS selectors. Restyling the app changes class names but not roles or labels, so it does not break the tests. The tests also check accessibility as a side effect: a button without an accessible name cannot be found.

### Setup Driver

`HttpSetupDriver` creates test data through the backend API, using Playwright's [`APIRequestContext`](https://playwright.dev/docs/api-testing). Each method throws on a failed response, so a setup failure reports itself rather than surfacing later as a confusing UI assertion:

```ts
// acceptance/drivers/HttpSetupDriver.ts
import type { APIRequestContext } from '@playwright/test';
import type { SetupDriver } from './types';

export class HttpSetupDriver implements SetupDriver {
  constructor(private api: APIRequestContext) {}

  async addProduct(sku: string, stock: number, price: number) {
    const res = await this.api.post('/api/products', { data: { sku, stock, price } });
    if (!res.ok()) throw new Error(`addProduct failed: ${res.status()}`);
  }

  async registerCustomer(name: string, country: string) {
    const res = await this.api.post('/api/customers', { data: { name, country } });
    if (!res.ok()) throw new Error(`registerCustomer failed: ${res.status()}`);
  }
}
```

## Layer 4: System Under Test

The SUT is the real React app plus its backend. The Playwright config points the tests at a deployed environment when `SUT_BASE_URL` is set, and otherwise starts the app locally with [`webServer`](https://playwright.dev/docs/test-webserver):

```ts
// playwright.config.ts
import { defineConfig } from '@playwright/test';

export default defineConfig({
  testDir: './acceptance/specs',
  fullyParallel: true, // safe because the DSL aliases test data
  use: { baseURL: process.env.SUT_BASE_URL ?? 'http://localhost:5173' },
  webServer: process.env.SUT_BASE_URL
    ? undefined
    : { command: 'npm run dev', url: 'http://localhost:5173', reuseExistingServer: true },
});
```

`OrderForm` is the component the UI driver talks to. Only its visible behaviour matters to the tests: the `Quantity` label, the `Place order` button, and the [`status`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/status_role) and [`alert`](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles/alert_role) roles on the result messages:

```tsx
// src/features/orders/OrderForm.tsx
import { useState } from 'react';

export function OrderForm({ sku }: { sku: string }) {
  const [quantity, setQuantity] = useState(1);
  const [result, setResult] = useState<
    { ok: true } | { ok: false; message: string } | null
  >(null);

  async function submit(e: React.FormEvent) {
    e.preventDefault();
    const res = await fetch('/api/orders', {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ sku, quantity }),
    });
    const body = await res.json();
    setResult(
      body.status === 'Accepted'
        ? { ok: true }
        : { ok: false, message: messageFor(body.rejectionReason) },
    );
  }

  return (
    <form onSubmit={submit}>
      <label>
        Quantity
        <input type="number" min={1} value={quantity}
               onChange={e => setQuantity(Number(e.target.value))} />
      </label>
      <button type="submit">Place order</button>

      {result?.ok && <p role="status">Order confirmed: {sku}</p>}
      {result && !result.ok && <p role="alert">{result.message}</p>}
    </form>
  );
}

const messageFor = (reason: string) =>
  reason === 'InsufficientStock' ? 'Sorry, not enough stock' : 'This product is no longer available';
```

## Project Layout

Each layer gets its own directory, which keeps the dependency direction visible: specs depend on the DSL, the DSL depends on driver interfaces, and only the drivers depend on Playwright's page API:

```text
acceptance/
  specs/      ← layer 1
  dsl/        ← layer 2
  drivers/    ← layer 3
  fixtures.ts
src/          ← layer 4 (the app)
```

## What the Layers Buy

The separation pays off when the system changes. The following table shows which layer absorbs each change:

| Change | Effect |
| --- | --- |
| UI redesign (new layout, renamed button, React Router route change) | Only `PlaywrightShopDriver` changes; the specs stay the same. |
| Checking business rules without the UI | An `HttpShopDriver` that implements `ShopUiDriver` calls the API directly and runs the same specs. |
| Running tests in parallel | Aliased data makes `fullyParallel: true` safe against a shared environment. |
| Slow test setup | `SetupDriver` uses the API, so only the behaviour under test goes through the browser. |

## React Testing Library as a Driver

A [React Testing Library](https://testing-library.com/docs/react-testing-library/intro/) (RTL) driver could render `<App />` in jsdom with a mocked backend, and Vitest could run the same DSL against it. That driver gives faster feedback. However, it produces a component test rather than an acceptance test, because it does not exercise the deployed system. Farley's model intends acceptance tests to run against the real, production-like system. Therefore, keep Playwright as the main driver and treat an RTL driver as an extra, faster check.

## Further Reading

- [Continuous Delivery (Humble and Farley)](https://continuousdelivery.com/) - the book that sets out acceptance testing as part of the deployment pipeline
- [Playwright - Locators](https://playwright.dev/docs/locators) - why role- and label-based locators are preferred over CSS selectors
- [Playwright - Fixtures](https://playwright.dev/docs/test-fixtures) - how `test.extend` builds per-test objects such as the DSL
