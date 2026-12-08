---
layout: post
title: "Mortgage Algorithms"
date: 2024-09-30 7:30:00 +1200
categories: ['property']
tags: ['mortgage', 'formulas']
---

Buying property usually requires getting a mortgage from a bank. This mortgage is a loan of funds secured by the property. Unfortunately, banks don't loan funds for free, they require a return on the mortgage. This return is the *interest* that is paid, with the *principal* being the original mortgage amount. The arrangement with the bank for repaying the mortgage will primarily be either:
- **Interest Only** - Repayments only pay the interest.
- **Principal & Interest (P&I)** - Repayments pay the interest and a portion of the principal.

Knowing the repayment amounts for a mortgage is valuable for understanding the cost of servicing the mortgage. While the general formulas for calculating these amounts are covered below, keep in mind that individual banks may vary these formulas. Also, banks typically compound a mortgage's interest on a daily basis, rather than applying the full interest rate once per annum. This increases the total amount of interest paid.


## Common Code

The following is common code for the calculations performed in subsequent code.

``` C#
public class Mortgage
{
    public decimal LengthInYears { get; init; } = 30;
    public decimal Principal { get; init; } = 100_000; // The original loan amount
    public decimal AnnualInterestRate { get; init; } = 0.05;
    public Frequency PaymentFrequency { get; init; } = Frequency.Monthly;
    public decimal DailyInterestRate => AnnualInterestRate / DaysInYear;

    public decimal GetTotalPayments()
    {
        var paymentsPerYear = DaysInYear / PaymentFrequency.GetIntervalInDays();

        return LengthInYears * paymentsPerYear;
    }

    public decimal CalculateAmortisedPaymentWithDailyCompounding() =>
        AmortisedPaymentAmount(
            GetFrequencyInterestRateWithDailyCompounding(),
            GetTotalPayments(),
            Principal);

    // The interest rate for the payment frequency.
    public decimal GetFrequencyInterestRateWithDailyCompounding() =>
        Math.Pow(1 + DailyInterestRate, PaymentFrequency.GetIntervalInDays()) - 1;
}
```


``` C#
public class Frequency
{
    public static Frequency Daily = new(nameof(Daily));
    public static Frequency Fortnightly = new(nameof(Fortnightly));
    public static Frequency Monthly = new(nameof(Monthly));
    public static Frequency Quarterly = new(nameof(Quarterly));
    public static Frequency Annually = new(nameof(Annually));

    private Frequency(string name)
    {
        Name = name;
    }

    public string Name { get; }

    // Returns the number of days between consecutive occurrences of this frequency.
    public decimal GetIntervalInDays() => this switch
    {
        Frequency.Daily => 1,
        Frequency.Fortnightly => 14,
        Frequency.Monthly => DaysInYear / 12,
        Frequency.Quarterly => DaysInYear / 4,
        Frequency.Annually => DaysInYear,
        _ => throw new ArgumentOutOfRangeException(
                            nameof(paymentFrequency),
                            $"Unknown Frequency: {paymentFrequency}"),
    };
};
```

```C#
const int MonthsInYear = 12;
const double DaysInYear = 365.25; // The .25 is to account for leap years.
```

```C#
/// The combined principal and interest amount for each payment.
/// The amortised payment amount multiplied by totalPayments
/// gives the total amount required to pay off the principal.
public decimal AmortisedPaymentAmount(
    decimal rate,
    decimal totalPayments,
    decimal principal)
{
    // $1 at the monthlyInterestRate over totalPayment periods
    var interestCompoundingFactor = Math.Pow(1 + rate, -totalPayments);

    return principal * rate / (1 - interestCompoundingFactor);

    // Alternatively, this could be
    // var interestCompoundingFactor = Math.Pow(1 + rate, totalPayments);
    // return principal * rate * interestCompoundingFactor / (interestCompoundingFactor - 1);
}
```


## Interest Only Calculation

Mortgages can be interest only. That is, only the interest gets paid, the principal does not decrease. A simply way of calculating the annual interest is `principal * annualInterestRate`. However, this only applies the full interest rate once per annum. Compounding the interest daily increases the total interest to pay, though this amount changes with payment frequency. The following code shows how the interest is calculated:


``` C#
public decimal CalculateAnnualInterestPaid(Mortgage mortgage)
{
    var frequencyInterval = mortgage.PaymentFrequency.GetIntervalInDays();
    var interestCompoundedForInterval = Math.Pow(1 + mortgage.DailyInterestRate, frequencyInterval) - 1; // The interest rate compounded daily for the period

    return mortgage.Principal * interestCompoundedForInterval * mortgage.PaymentsPerYear;
}
```

Applying this code shows that the less frequent the interest payments, the greater the total annual interest paid. This following table presents this for a principal of $100,000 and a 5% interest rate:

| Payment Frequency | Total Annual Interest |
| ---               | ---:                  |
| Daily             | $5,000.00             |
| Fortnightly       | $5,004.45             |
| Monthly           | $5,010.09             |
| Quarterly         | $5,031.03             |
| Annually          | $5,126.75             |

While interest only does not reduce the principal, the payments will be less than paying P&I.


## Principal & Interest (P&I)

Banks typically amortise P&I mortgage repayments. This means the payments are consistent both in their amount and their frequency for the duration of the fixed mortgage rate. Initially payments are primarily paying interest. Though as each payment reduces the principal, the interest portion subsequently decreases. The following code calculates the amortised monthly mortgage payments for a 30 year mortgage:

```C#
public decimal CalculateMonthlyAmortisedPaymentAmount(Mortgage mortgage)
{
    var monthlyInterestRate = mortgage.AnnualInterestRate / MonthsInYear;
    var numberOfMonthlyPayments = mortgage.LengthInYears * MonthsInYear;

    return AmortisedPaymentAmount(
        monthlyInterestRate,
        numberOfMonthlyPayments,
        mortgage.Principal);
}
```

With a principal of $100,000 and a 5% interest rate, the monthly payment will be $536.82. However, this implementation compounds interest monthly. The following implementation calculates the monthly payment when compounding interest daily:

```C#
public decimal CalculateMonthlyAmortisedPaymentWithDailyCompounding(
    Mortgage mortgage)
{
    var monthlyInterestRate = Math.Pow(1 + mortgage.DailyInterestRate, DaysInYear / MonthsInYear) - 1;
    var numberOfMonthlyPayments = loanLengthInYears * MonthsInYear;

    return AmortisedPaymentAmount(
        monthlyInterestRate,
        numberOfMonthlyPayments,
        mortgagePrincipal);
}
```

This daily compounding changes the monthly payment to $537.44. While at first glance this is only $0.62, when multiplied by the 360 monthly payments (`numberOfMonthlyPayments`), the additional amount paid to the bank becomes $223.20.

The `Mortgage.CalculateAmortisedPaymentWitDailyCompounding` implementation calculates the amortised payment amount at the specified `PaymentFrequency` with daily compounding.

The mortgage length will often encompass leap years. The leap day should be included in calculations as it will have a slight impact on the interest amount. Averaging a year to have 365.25 days helps account for leap years across the whole mortgage. However, this is not precise for any individual year, nor for the whole mortgage depending on how many leap years it contains. The total days is better calculated as the exact number of days between two dates.

Like averaging the number of days in a year, averaging the number of days per month across the year also loses some accuracy. Monthly interest should be calculated for the number of days in the given month. The above implementation simplifies the calculation.

It is worth noting that if the interest rate changes, the amortised payment amount needs to be recalculated. The recalculation will use the outstanding principal and remaining mortgage length.


### Principal & Interest Portions

Each amortised payment has a principal portion and an interest portion. The principal portion increases with each subsequent payment. The following implementations show how to calculate these principal and interest portions.

The total interest that is paid across the life of the mortgage is calculated using the following:

**All code in this section needs to be checked and possibly simplified.**

```C#
public decimal CalculateTotalInterestPaid(Mortgage mortgage)
{
    var amortisedPaymentAmount = mortgage.CalculateAmortisedPaymentWithDailyCompounding();

    var totalAmountPaid = amortisedPaymentAmount * mortgage.GetTotalPayments();

    return totalAmountPaid - mortgage.PrincipalAmount;
}
```

Calculate the principal still owing at a given payment:

```C#
// The principal owed. Eg: payment 0 is total principal amount.
// payment 1 (the first payment) the principal is less than original
// Payment 1 is the first payment 
public (decimal PrincipalOutstanding, decimal InterestOutstanding) CalculatePrincipalAndInterestRemainingAfterPayment(
    Mortgage mortgage,
    int paymentNumber)
{
    // The multiplier that calculates the interest amount for
    // the frequency length with daily compounding. 
    var frequencyInterestRate = mortgage.GetFrequencyInterestRateWithDailyCompounding();
    // The amount to pay at each payment (combines principal and interest)
    var amortisedPaymentAmount = mortgage.CalculateAmortisedPaymentWithDailyCompounding();
    // The multiplier that calculates the compounded interest amount for
    // the given number of frequency payments.
    var compoundedFrequencyRate = Math.Pow(1 + frequencyInterestRate, paymentNumber);

    // The principal plus the compounded amount
    // This is the principal plus the interest if it was not paid
    // at each payment
    var compoundedAmount = mortgage.Principal * compoundedFrequencyRate;

    // multiplier for the amortised amount for the deductions from the
    // compound amount
    var something = (1 - compoundedFrequencyRate) / frequencyInterestRate

    return compoundedAmount + amortisedPaymentAmount * something;
}
```


Calculate the total principal and interest paid so far after paying a given payment:

```C#
public (decimal TotalPrincipalPaid, decimal TotalInterestPaid) CalculateTotalPrincipalAndInterestPaidAfterPayment(
    Mortgage mortgage,
    int paymentNumber)
{
    var frequencyInterestRate = mortgage.GetFrequencyInterestRateWithDailyCompounding();
    var amortisedPaymentAmount = mortgage.CalculateAmortisedPaymentWithDailyCompounding();

    var compoundedRate = POW(1 + frequencyInterestRate, paymentNumber) - 1;

    var totalPrincipalPaid = compoundRate * (amortisedPaymentAmount / frequencyInterestRate - mortgage.PrincipalAmount);

    var totalInterestPaid = amortisedPaymentAmount * paymentNumber - totalPrincipalPaid;

    return (totalPrincipalPaid, totalInterestPaid);
}
```


```C#
public (decimal PrincipalOutstanding, decimal InterestOutstanding) CalculateTotalPrincipalAndInterestOutstandingAtGivenPayment(
    Mortgage mortgage,
    int paymentNumber)
{
    var amortisedPaymentAmount = mortgage.CalculateAmortisedPaymentWithDailyCompounding();

    var frequencyInterestRate = mortgage.FrequencyInterestRateWithDailyCompounding();

    var interestRate = Math.Pow(1 + frequencyInterestRate, paymentNumber);

    var principalOutstanding = mortgage.PrincipalAmount * interestRate - amortisedPaymentAmount * (1 - interestRate) / frequencyInterestRate;

    var interestOutstanding = 

    return (principalOutstanding, interestOutstanding);

}
```




```C#
public (decimal Principal, decimal Interest) CalculatePrincipalAndInterestPortionOfGivenPayment(
    Mortgage mortgage,
    int paymentNumber)
{

}
```

The following calculates the principal remaining to be paid at a given payment:



Subtracting this from the original principal amount will give the total principal paid so far, or it can be calculated this way:

```C#
public decimal CalculateTotalPrincipalPaidAtGivenPayment(
    Mortgage mortgage,
    int paymentNumber)
{
    var amortisedPaymentAmount = mortgage.CalculateAmortisedPaymentWithDailyCompounding();

    var frequencyInterestRate = mortgage.FrequencyInterestRateWithDailyCompounding();

    var compoundedInterestRate = 1 - Math.Pow(1 + frequencyInterestRate, paymentNumber);

    return compoundedInterestRate * (mortgage.PrincipalAmount - amortisedPaymentAmount / frequencyInterestRate);
}
```


```C#
public decimal CalculateTotalInterestPaidAtGivenPayment(
    Mortgage mortgage,
    int paymentNumber)
{
    var amortisedPaymentAmount = mortgage.CalculateAmortisedPaymentWithDailyCompounding();

    var frequencyInterestRate = mortgage.FrequencyInterestRateWithDailyCompounding();


}
```


### Increasing Principal Payments

How does the loan term change when increasing the principal portion?

How much does it decrease the total amount of interest to pay?


``` c#
public decimal CalculateLoanLengthWithCustomPrincipalPayment(
    decimal mortgagePrincipal,
    decimal annualInterestRate,
    decimal principalPaymentAmount,
    Frequency paymentFrequency)
{
    // What is the loan length in years given the input parameters
    // or how many payments there will be
    // principalPaymentAmount needs to be >= 0.
    // principalPaymentAmount of 0 should return some representation of infinity.
    // Though for these calculation lets not worry about edge cases, just note them separately.
}

var totalPayments = days between start date and end date;
var mortgagePrincipal = 100_000M; // decimal loan amount
var annualInterestRate = 0.05M; // 5%
var monthlyInterestRate = annualInterestRate / 12;

var interestCompoundingFactor = Math.Pow(1 + monthlyInterestRate, totalPayments); // $1 at the monthlyInterestRate over totalPayment periods

var monthlyPayment = mortgagePrincipal * monthlyInterestRate * interestCompoundingFactor / (interestCompoundingFactor - 1);
```
