## Setting up the `analysis_options.yaml` file

Linting is a lot easier to get started with at the beginning of a project. If you want to apply lint rules to an existing code base, you can manually add all the rules you would like to implement in `analysis_options.yaml`, comment them all out and then uncomment them in small batches. Simply run `flutter analysis` before committing.

1. At the root of the project, next to `pubspec.yaml`, create a new file `analysis_options.yaml`.
2. To use the rules currently used by the Flutter team, copy the contents from the [raw](https://raw.githubusercontent.com/flutter/flutter/master/analysis_options.yaml) analysis file in the [Flutter repo](https://github.com/flutter/flutter/blob/master/analysis_options.yaml)
3. To keep flagging TODO comments, set `errors: todo: info` (rather than `ignore` or `warning`)
4. You can turn off `strong-mode` by setting `implicit-dynamic` to `true`. This assumes that when type isn't specified, it's implicitly dynamic, and you should definitely do this if you like type inference.
5. Comment out the rules you don't want to check for right now. Note that just because there's a rule for something, you might not want to use it! Some are actually in conflict with each other, or are in conflict with _Effective Dart_'s dos-and-don'ts, or haven't been tested yet. Some cause too many false positives.
6. Run `flutter analysis` or simply save the `analysis_options.yaml` file and your IDE will take care of the rest.

But how do you decide *which* lint rules to enforce? 🤔

## List of internally enforced rules at Google

These are in the pedantic package, and actually the list is a lot shorter than the list of possible lint rules. It's a good idea to use `pedantic` to ensure future updates from Google

```yaml
linter:
  rules:
    - avoid_empty_else
    - avoid_init_to_null
    - avoid_relative_lib_imports
    - avoid_return_types_on_setters
    - avoid_shadowing_type_parameters
    - avoid_types_as_parameter_names
    - curly_braces_in_flow_control_structures
    - empty_catches
    - empty_constructor_bodies
    - library_names
    - library_prefixes
    - no_duplicate_case_values
    - null_closures
    - prefer_contains
    - prefer_equal_for_default_values
    - prefer_is_empty
    - prefer_is_not_empty
    - prefer_iterable_whereType
    - recursive_getters
    - slash_for_doc_comments
    - type_init_formals
    - unawaited_futures
    - unnecessary_const
    - unnecessary_new
    - unnecessary_null_in_if_null_operators
    - unrelated_type_equality_checks
    - use_rethrow_when_possible
    - valid_regexps
```

Source: https://github.com/dart-lang/pedantic/blob/master/lib/analysis_options.1.8.0.yaml

## The `pedantic` package

[The `pedantic` package](https://pub.dev/packages/pedantic)

copy-paste from the README.md:

> #### Using Static Analysis
>
> Here is how static analysis is used internally at Google:
> 
> - By default we disallow checking in code with any errors, warnings, or hints.
>   - The TODO hint is a permanent exception.
>   - Deprecation hints are a permanent exception. Deprecations are handled separately on a case by case basis.
>   - `unnecessary_no_such_method`, `unused_element`, `unused_field` and `unused_local_variable` are allowed.
>   - When a new SDK version adds new errors, warnings or hints, we either clean up everything before switching SDK version or maintain a whitelist of allowed violations so it can be gradually cleaned up.
> - Lints are considered and enabled on a case by case basis. When enabling a lint we first clean up all pre-existing violations. After it's enabled, any attempt to check in a further violation will be blocked.

### Setting up `pedantic`

1. Declare a dependency in `pubspec.yaml`
  ```yaml
  # If you use `package:pedantic/pedantic.dart`, add a normal dependency.
  dependencies:
    pedantic: ^1.8.0

  # Or, if you just want `analysis_options.yaml`, it can be a dev dependency.
  dev_dependencies:
    pedantic: ^1.8.0
  ```
  Not sure which you need? See point 4. for a reason why you might want to use a normal dependency.

2. After running `flutter packages get`, include the package in the `analysis_options.yaml` file:
  
  ```yaml
  include: package:pedantic/analysis_options.yaml
  ```

3. Make sure that you're using the correct syntax (a YAML dictionary, rather than a YAML list) if you want to add or disable some lint rules, or else the rules from `pedantic/analysis_options.yaml` might not run:

  ```yaml
  include: package:pedantic/analysis_options.yaml
  
  linter:
    rules:
      avoid_shadowing_type_parameters: false
      await_only_futures: true
  ```

  Note that:
  - the dash `-` before the rule name is omitted
  - `: false` or `: true` after the rule toggles it to be disabled vs included
  - you cannot mix the YAML list syntax with the YAML dictionary syntax

4. If you added `pedantic` as a normal dependency, you can now also include it in your code. One of the interesting functions is `unawaited()`, which you can use to wrap around any code in an `async` function that you do not need to `await` for. This signals to the linter that you have not simply forgotten the `await` keyword.

#### Sources

- Effective Dart guides are here: [_Effective Dart_](https://dart.dev/guides/language/effective-dart)
- Linter on github to check what the rules mean: [Linter for Dart: Lint rules](https://dart-lang.github.io/linter/lints/)
- [The analysis options file](https://dart.dev/guides/language/analysis-options#the-analysis-options-file)
- [Setting up Lint Rules in Dart-Flutter](https://medium.com/podiihq/setting-up-lint-rules-in-dart-flutter-1ebbed0418a6)
- [The `pedantic` package](https://pub.dev/packages/pedantic)
