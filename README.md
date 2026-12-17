# Price calculator library

> **This library is no longer maintained.** There will be no further releases, including bug fixes and security updates.

<p align=center>
	<a href="https://packagist.org/packages/sunfoxcz/price-calculator"><img src="https://badgen.net/packagist/v/sunfoxcz/price-calculator"></a>
	<a href="https://packagist.org/packages/sunfoxcz/price-calculator"><img src="https://badgen.net/packagist/php/sunfoxcz/price-calculator"></a>
	<a href="https://github.com/sunfoxcz/price-calculator"><img src="https://badgen.net/github/license/sunfoxcz/price-calculator"></a>
</p>

This library calculates prices before and after discounts and VAT. It can also work backwards from a price that includes VAT.

## Alternatives

- [whitecube/php-prices](https://github.com/whitecube/php-prices) combines discounts, VAT, other taxes and quantities in a single price object. See the migration example below.
- [brick/money](https://github.com/brick/money) provides exact arithmetic and explicit rounding for applications with their own pricing rules. Use `RationalMoney` to defer rounding until the final step.
- [moneyphp/money](https://github.com/moneyphp/money) represents amounts in minor currency units, such as cents. It supports arithmetic, allocation and currency conversion.

If you calculate prices backwards, test your rounding rules before migrating. At 21% VAT, a gross price of 100.00 gives a net price of 82.64 when rounded to cents. Adding VAT back to that rounded amount gives 99.99.

### Migrating to Whitecube

```bash
composer require "whitecube/php-prices:^3.3"
```

This example calculates the price of one item in EUR. A 10% discount leaves 90% of the base price. The modifier rounds that amount to cents before Whitecube applies 21% VAT.

```php
<?php declare(strict_types=1);

use Whitecube\Price\Modifier;
use Whitecube\Price\Price;

require __DIR__ . '/vendor/autoload.php';

$price = Price::of('1983.48', 'EUR')
	->addDiscount(function (Modifier $discount): void {
		$discount->multiply('0.90', Price::getRounding('exclusive'));
	})
	->setVat(21);

echo $price->base(), PHP_EOL;                      // EUR 1983.48
echo $price->exclusive(perUnit: true), PHP_EOL;    // EUR 1785.13
echo $price->vat()->money(perUnit: true), PHP_EOL; // EUR 374.88
echo $price->inclusive(perUnit: true), PHP_EOL;    // EUR 2160.01
```

## Legacy API reference

### Installation

```bash
composer require sunfoxcz/price-calculator
```

### Usage

```php
<?php declare(strict_types=1);

use Sunfox\PriceCalculator\Discount\PercentDiscount;
use Sunfox\PriceCalculator\PriceCalculator;

/* @var Sunfox\PriceCalculator\PriceCalculatorResult $calc */
$calc = (new PriceCalculator)
	->setBasePrice(1983.48)
	->setDiscount(new PercentDiscount(10.0))
	->setVatRate(21.0)
	->calculate();

$calc->getBasePrice(); // price without VAT and discount
$calc->getDiscount();  // discount object or null
$calc->getPrice();     // price after discount without VAT
$calc->getVatRate();   // VAT rate in percent
$calc->getVat();       // VAT value
$calc->getPriceVat();  // price after discount with VAT
$calc->toArray();      // results as an array

$calc->getCalculator(); // Sunfox\PriceCalculator\PriceCalculator
```
