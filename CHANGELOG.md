# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

For a full diff see [`0.10.1...main`][0.10.1...main].

## [`0.10.1`][0.10.1]

For a full diff see [`0.10.0...0.10.1`][0.10.0...0.10.1].

### Changed

- Required `ergebnis/rector-rules:~1.26.1` ([#132]), by [@localheinz]

## [`0.10.0`][0.10.0]

For a full diff see [`0.9.0...0.10.0`][0.9.0...0.10.0].

### Changed

- Enabled `Ergebnis\Rector\Rules\Statements\Ifs\SplitGuardClauseByConditionRector` in all rule sets ([#123]), by [@localheinz]
- Required `ergebnis/rector-rules:~1.26.0` ([#131]), by [@localheinz]

## [`0.9.0`][0.9.0]

For a full diff see [`0.8.0...0.9.0`][0.8.0...0.9.0].

### Changed

- Required `rector/rector:~2.9.8`, disabled `Rector\CodeQuality\Rector\ClassMethod\RemoveReturnFromMagicSetRector`, `Rector\CodeQuality\Rector\FuncCall\ArrayFilterPregMatchToBoolRector`, `Rector\CodeQuality\Rector\StmtsAwareInterface\MergeAssignAndCoalesceAssignRector`, `Rector\Codeception\Rector\ClassMethod\DataProviderAnnotationToCodeceptionAttributeRector`, `Rector\Pest\CodeQuality\Rector\Expression\ExpectCountToHaveCountRector`, `Rector\Pest\CodeQuality\Rector\Expression\ExpectIdenticalToToBeRector`, `Rector\Pest\CodeQuality\Rector\MethodCall\ToBeToSpecificMatcherRector`, `Rector\Pest\CodeQuality\Rector\MethodCall\ToEqualToToBeRector`, `Rector\TypeDeclaration\Rector\ClassLike\OwnClassNameToSelfRector`, `Rector\TypeDeclaration\Rector\ClassLike\OwnClassTypeToSelfRector`, and `Rector\TypeDeclaration\Rector\ClassMethod\ReturnStaticDocblockToNativeStaticRector`, and removed the deprecated `Rector\DeadCode\Rector\ClassMethod\RemoveUnusedPublicMethodParameterRector`, `Rector\PHPUnit\AnnotationsToAttributes\Rector\ClassMethod\DataProviderAnnotationToCodeceptionAttributeRector`, and `Rector\PHPUnit\CodeQuality\Rector\MethodCall\StringCastAssertStringContainsStringRector` in all rule sets ([#116]), by [@localheinz]
- Enabled `Rector\TypeDeclaration\Rector\ClassMethod\ReturnStaticDocblockToNativeStaticRector` in the rule sets for PHP 8.0 and above ([#117]), by [@localheinz]
- Enabled `Rector\CodeQuality\Rector\ClassMethod\RemoveReturnFromMagicSetRector` in all rule sets ([#118]), by [@localheinz]
- Enabled `Rector\CodeQuality\Rector\FuncCall\ArrayFilterPregMatchToBoolRector` in all rule sets ([#119]), by [@localheinz]
- Enabled `Rector\TypeDeclaration\Rector\ClassLike\OwnClassNameToSelfRector` in all rule sets ([#121]), by [@localheinz]
- Enabled `Rector\TypeDeclaration\Rector\ClassLike\OwnClassTypeToSelfRector` in all rule sets ([#122]), by [@localheinz]

## [`0.8.0`][0.8.0]

For a full diff see [`0.7.0...0.8.0`][0.7.0...0.8.0].

### Changed

- Required `rector/rector:~2.9.7`, disabled `Rector\CodingStyle\Rector\FuncCall\CanonicalHeaderNameRector`, and removed the deprecated `Rector\CodingStyle\Rector\Catch_\CatchExceptionNameMatchingTypeRector`, `Rector\DeadCode\Rector\MethodCall\RemoveNullArgOnNullDefaultParamRector`, and `Rector\DeadCode\Rector\MethodCall\RemoveNullNamedArgOnNullDefaultParamRector` in all rule sets ([#111]), by [@localheinz]

## [`0.7.0`][0.7.0]

For a full diff see [`0.6.1...0.7.0`][0.6.1...0.7.0].

### Changed

- Required `rector/rector:~2.9.5`, disabled `Rector\PHPUnit\AnnotationsToAttributes\Rector\ClassMethod\DataProviderAnnotationToCodeceptionAttributeRector`, and removed the deprecated `Rector\CodeQuality\Rector\ClassMethod\LocallyCalledStaticMethodToNonStaticRector`, `Rector\CodingStyle\Rector\ClassLike\NewlineBetweenClassLikeStmtsRector`, `Rector\CodingStyle\Rector\ClassMethod\NewlineBeforeNewAssignSetRector`, `Rector\Php73\Rector\String_\SensitiveHereNowDocRector`, `Rector\Php84\Rector\MethodCall\NewMethodCallWithoutParenthesesRector`, and `Rector\PHPUnit\CodeQuality\Rector\MethodCall\AssertEqualsOrAssertSameFloatParameterToSpecificMethodsTypeRector` in all rule sets ([#106]), by [@localheinz]

## [`0.6.1`][0.6.1]

For a full diff see [`0.6.0...0.6.1`][0.6.0...0.6.1].

### Changed

- Required `rector/rector:~2.9.4` ([#102]), by [@localheinz]

## [`0.6.0`][0.6.0]

For a full diff see [`0.5.0...0.6.0`][0.5.0...0.6.0].

### Changed

- Required `rector/rector:~2.9.3`, disabled the `Rector\Pest` rules, and removed the deprecated `Rector\PHPUnit\CodeQuality\Rector\ClassMethod\EntityDocumentCreateMockToDirectNewRector` in all rule sets ([#100]), by [@localheinz]

## [`0.5.0`][0.5.0]

For a full diff see [`0.4.0...0.5.0`][0.4.0...0.5.0].

### Changed

- Enabled `Ergebnis\Rector\Rules\Expressions\Arrays\SortAssociativeArrayByKeyRector` in all rule sets ([#81]), by [@localheinz]

## [`0.4.0`][0.4.0]

For a full diff see [`0.3.1...0.4.0`][0.3.1...0.4.0].

### Changed

- Disabled `Rector\CodeQuality\Rector\If_\SimplifyIfReturnBoolRector` in all rule sets ([#79]), by [@localheinz]
- Disabled `Rector\Php73\Rector\String_\SensitiveHereNowDocRector` in all rule sets ([#80]), by [@localheinz]

## [`0.3.1`][0.3.1]

For a full diff see [`0.3.0...0.3.1`][0.3.0...0.3.1].

### Fixed

- Required `ergebnis/rector-rules:~1.22.2` ([#78]), by [@localheinz]

## [`0.3.0`][0.3.0]

For a full diff see [`0.2.0...0.3.0`][0.2.0...0.3.0].

### Added

- Added rules for `phpunit/phpunit` to all rule sets, enabled for the version of `phpunit/phpunit` that supports the lowest PHP version of the rule set ([#77]), by [@localheinz]

## [`0.2.0`][0.2.0]

For a full diff see [`0.1.0...0.2.0`][0.1.0...0.2.0].

### Changed

- Disabled `Rector\TypeDeclaration\Rector\FuncCall\AddArrayFunctionClosureParamTypeRector` in all rule sets ([#61]), by [@localheinz]
- Disabled `Rector\TypeDeclaration\Rector\FuncCall\AddArrayAnyAllClosureParamTypeRector` in all rule sets ([#62]), by [@localheinz]
- Disabled `Rector\TypeDeclaration\Rector\FunctionLike\AddClosureParamTypeForArrayMapRector` in all rule sets ([#63]), by [@localheinz]
- Disabled `Rector\TypeDeclaration\Rector\FunctionLike\AddClosureParamTypeForArrayReduceRector` in all rule sets ([#64]), by [@localheinz]
- Disabled `Rector\TypeDeclaration\Rector\FunctionLike\AddClosureParamTypeFromIterableMethodCallRector` in all rule sets ([#65]), by [@localheinz]
- Disabled `Ergebnis\Rector\Rules\Expressions\Arrays\SortAssociativeArrayByKeyRector` in all rule sets ([#66]), by [@localheinz]
- Required `ergebnis/rector-rules:~1.22.1` ([#75]), by [@localheinz]

## [`0.1.0`][0.1.0]

For a full diff see [`40a25bc...0.1.0`][40a25bc...0.1.0].

### Added

- Added `Factory`, `PhpVersion`, `Rules`, `RuleSet`, and `RuleSet\Php53` rule set ([#3]), by [@localheinz]
- Added `RuleSet\Php54` rule set ([#4]), by [@localheinz]
- Added `RuleSet\Php55` rule set ([#5]), by [@localheinz]
- Added `RuleSet\Php56` rule set ([#6]), by [@localheinz]
- Added `RuleSet\Php70` rule set ([#7]), by [@localheinz]
- Added `RuleSet\Php71` rule set ([#8]), by [@localheinz]
- Added `RuleSet\Php72` rule set ([#9]), by [@localheinz]
- Added `RuleSet\Php73` rule set ([#10]), by [@localheinz]
- Added `RuleSet\Php74` rule set ([#11]), by [@localheinz]
- Added `RuleSet\Php80` rule set ([#12]), by [@localheinz]
- Added `RuleSet\Php81` rule set ([#13]), by [@localheinz]
- Added `RuleSet\Php82` rule set ([#14]), by [@localheinz]
- Added `RuleSet\Php83` rule set ([#15]), by [@localheinz]
- Added `RuleSet\Php84` rule set ([#16]), by [@localheinz]
- Added `RuleSet\Php85` rule set ([#17]), by [@localheinz]
- Added support for PHP 8.6 ([#46]), by [@localheinz]
- Added `RuleSet\Php86` rule set ([#55]), by [@localheinz]

### Changed

- Allowed installation on PHP 8.7 ([#52]), by [@localheinz]
- Required `rector/rector:^2.9.2` ([#57]), by [@localheinz]

[0.1.0]: https://github.com/ergebnis/rector-config/releases/tag/0.1.0
[0.1.0...0.2.0]: https://github.com/ergebnis/rector-config/compare/0.1.0...0.2.0
[0.2.0]: https://github.com/ergebnis/rector-config/releases/tag/0.2.0
[0.2.0...0.3.0]: https://github.com/ergebnis/rector-config/compare/0.2.0...0.3.0
[0.3.0]: https://github.com/ergebnis/rector-config/releases/tag/0.3.0
[0.3.0...0.3.1]: https://github.com/ergebnis/rector-config/compare/0.3.0...0.3.1
[0.3.1]: https://github.com/ergebnis/rector-config/releases/tag/0.3.1
[0.3.1...0.4.0]: https://github.com/ergebnis/rector-config/compare/0.3.1...0.4.0
[0.4.0]: https://github.com/ergebnis/rector-config/releases/tag/0.4.0
[0.4.0...0.5.0]: https://github.com/ergebnis/rector-config/compare/0.4.0...0.5.0
[0.5.0]: https://github.com/ergebnis/rector-config/releases/tag/0.5.0
[0.5.0...0.6.0]: https://github.com/ergebnis/rector-config/compare/0.5.0...0.6.0
[0.6.0]: https://github.com/ergebnis/rector-config/releases/tag/0.6.0
[0.6.0...0.6.1]: https://github.com/ergebnis/rector-config/compare/0.6.0...0.6.1
[0.6.1]: https://github.com/ergebnis/rector-config/releases/tag/0.6.1
[0.6.1...0.7.0]: https://github.com/ergebnis/rector-config/compare/0.6.1...0.7.0
[0.7.0]: https://github.com/ergebnis/rector-config/releases/tag/0.7.0
[0.7.0...0.8.0]: https://github.com/ergebnis/rector-config/compare/0.7.0...0.8.0
[0.8.0]: https://github.com/ergebnis/rector-config/releases/tag/0.8.0
[0.8.0...0.9.0]: https://github.com/ergebnis/rector-config/compare/0.8.0...0.9.0
[0.9.0]: https://github.com/ergebnis/rector-config/releases/tag/0.9.0
[0.10.0]: https://github.com/ergebnis/rector-config/releases/tag/0.10.0
[0.9.0...0.10.0]: https://github.com/ergebnis/rector-config/compare/0.9.0...0.10.0
[0.10.1]: https://github.com/ergebnis/rector-config/releases/tag/0.10.1
[0.10.0...0.10.1]: https://github.com/ergebnis/rector-config/compare/0.10.0...0.10.1
[0.10.1...main]: https://github.com/ergebnis/rector-config/compare/0.10.1...main
[40a25bc...0.1.0]: https://github.com/ergebnis/rector-config/compare/40a25bc...0.1.0

[#3]: https://github.com/ergebnis/rector-config/pull/3
[#4]: https://github.com/ergebnis/rector-config/pull/4
[#5]: https://github.com/ergebnis/rector-config/pull/5
[#6]: https://github.com/ergebnis/rector-config/pull/6
[#7]: https://github.com/ergebnis/rector-config/pull/7
[#8]: https://github.com/ergebnis/rector-config/pull/8
[#9]: https://github.com/ergebnis/rector-config/pull/9
[#10]: https://github.com/ergebnis/rector-config/pull/10
[#11]: https://github.com/ergebnis/rector-config/pull/11
[#12]: https://github.com/ergebnis/rector-config/pull/12
[#13]: https://github.com/ergebnis/rector-config/pull/13
[#14]: https://github.com/ergebnis/rector-config/pull/14
[#15]: https://github.com/ergebnis/rector-config/pull/15
[#16]: https://github.com/ergebnis/rector-config/pull/16
[#17]: https://github.com/ergebnis/rector-config/pull/17
[#46]: https://github.com/ergebnis/rector-config/pull/46
[#52]: https://github.com/ergebnis/rector-config/pull/52
[#55]: https://github.com/ergebnis/rector-config/pull/55
[#57]: https://github.com/ergebnis/rector-config/pull/57
[#61]: https://github.com/ergebnis/rector-config/pull/61
[#62]: https://github.com/ergebnis/rector-config/pull/62
[#63]: https://github.com/ergebnis/rector-config/pull/63
[#64]: https://github.com/ergebnis/rector-config/pull/64
[#65]: https://github.com/ergebnis/rector-config/pull/65
[#66]: https://github.com/ergebnis/rector-config/pull/66
[#75]: https://github.com/ergebnis/rector-config/pull/75
[#77]: https://github.com/ergebnis/rector-config/pull/77
[#78]: https://github.com/ergebnis/rector-config/pull/78
[#79]: https://github.com/ergebnis/rector-config/pull/79
[#80]: https://github.com/ergebnis/rector-config/pull/80
[#81]: https://github.com/ergebnis/rector-config/pull/81
[#100]: https://github.com/ergebnis/rector-config/pull/100
[#102]: https://github.com/ergebnis/rector-config/pull/102
[#106]: https://github.com/ergebnis/rector-config/pull/106
[#111]: https://github.com/ergebnis/rector-config/pull/111
[#116]: https://github.com/ergebnis/rector-config/pull/116
[#117]: https://github.com/ergebnis/rector-config/pull/117
[#118]: https://github.com/ergebnis/rector-config/pull/118
[#119]: https://github.com/ergebnis/rector-config/pull/119
[#121]: https://github.com/ergebnis/rector-config/pull/121
[#122]: https://github.com/ergebnis/rector-config/pull/122
[#123]: https://github.com/ergebnis/rector-config/pull/123
[#131]: https://github.com/ergebnis/rector-config/pull/131
[#132]: https://github.com/ergebnis/rector-config/pull/132

[@localheinz]: https://github.com/localheinz
