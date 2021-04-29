## Factories

Validation is built with two kinds of factories in mind:

* Rule factories, which create a myriad number of Rule types.
* Filter factories, which create Filter types.

Two implementations come out-of-the-box, respectively:

* `FigTree\Validation\RuleFactory` which comes with the [default Rule generators](https://github.com/figtree-php/validation/wiki/Rule-Types).
* `FigTree\Validation\FilterFactory` which creates general purpose Filters.

The `FilterFactory` takes a Rule factory instance and uses it when creating new Filters.

	$ruleFactory = new RuleFactory();
	$filterFactory = new FilterFactory($ruleFactory);

If using a Container, you can then add an entry `FilterFactory` to create new Filters.
To use the `FilterFactory`, pass in a `Closure` which takes the `RuleFactory` as a
parameter and returns an array of Rules:

	$filter = $filterFactory->create(Closure::fromCallable(function (RuleFactory $rules) {
		$rules = [
			'int' => $rules->validInt(0, 10),
		];

		return $rules;
	}));

You can then use the resulting Filter to filter input:

	$addEmpty = true; // add empty keys as null
	$filteredData = $filter->filterArray($data, $addEmpty);
