```dart
// Anton Ustinoff <a.a.ustinoff@gmail.com>

import 'package:example/src/common/constant/constants.dart';
import 'package:example/src/common/localization/localization.dart';
import 'package:example/src/common/util/country_picker_state_mixin.dart';
import 'package:example/src/common/widget/common_header.dart';
import 'package:example/src/common/widget/common_padding.dart';
import 'package:flutter/cupertino.dart';
import 'package:flutter/material.dart';
import 'package:flutter_simple_country_picker/flutter_simple_country_picker.dart';


/// {@template county_picker_mobile_preview}
/// MobilePreview widget.
/// {@endtemplate}
class MobilePreview extends StatefulWidget {
  /// {@macro county_picker_mobile_preview}
  const MobilePreview({super.key});

  /// Title of the widget.
  static const String title = 'Preview Mobile';

  @override
  State<MobilePreview> createState() => _MobilePreviewState();
}

/// State for [MobilePreview].
class _MobilePreviewState extends State<MobilePreview>
    with CountryPickerPreviewStateMixin {
  final ValueNotifier<String> _countryPhoneController = ValueNotifier('');

  @override
  void dispose() {
    _countryPhoneController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) => Scaffold(
        appBar: const CommonHeader(title: MobilePreview.title),
        body: SafeArea(
          child: Padding(
            padding: CommonPadding.of(context),
            child: Column(
              mainAxisAlignment: MainAxisAlignment.center,
              children: [
                CountryPhoneInput(
                  key: const ValueKey<String>('country_phone_input'),
                  filter: kFilteredCountries,
                  controller: _countryPhoneController,
                ),
                const SizedBox(height: kDefaultPadding),

                // --- Password input --- //
                DecoratedBox(
                  decoration: BoxDecoration(
                    color: CupertinoDynamicColor.resolve(
                      CupertinoColors.secondarySystemBackground,
                      context,
                    ),
                    borderRadius: const BorderRadius.all(Radius.circular(10)),
                  ),
                  child: ConstrainedBox(
                    constraints: const BoxConstraints(minHeight: 56),
                    child: Center(
                      child: TextFormField(
                        decoration: InputDecoration(
                          hintStyle: Theme.of(context).textTheme.bodyLarge,
                          hintText:
                              ExampleLocalization.of(context).passwordLable,
                          border: InputBorder.none,
                          contentPadding: const EdgeInsets.symmetric(
                            horizontal: kDefaultPadding,
                          ),
                        ),
                      ),
                    ),
                  ),
                ),
                const SizedBox(height: kDefaultPadding * 2),

                // --- Submit button --- //
                SizedBox(
                  width: double.infinity,
                  child: CupertinoButton.filled(
                    padding: const EdgeInsets.symmetric(
                      horizontal: kDefaultPadding,
                    ),
                    onPressed: onSubmit,
                    child: const Text('Submit'),
                  ),
                ),
                const SizedBox(height: kDefaultPadding * 2),

                SizedBox(
                  width: double.infinity,
                  child: CupertinoButton.filled(
                    key: const ValueKey<String>('full_picker_button'),
                    padding: const EdgeInsets.symmetric(
                      horizontal: kDefaultPadding,
                    ),
                    onPressed: () => showCountryPicker(
                      context: context,
                      // Can be used to exclude one ore more country
                      // from the countries list. Optional.
                      exclude: ['KN', 'MF'],
                      favorite: ['RU'],
                      // Shows phone code before the country name. Optional.
                      showPhoneCode: true,
                      onSelect: onSelect,
                    ),
                    child: const Text('Show full picker'),
                  ),
                ),
                const SizedBox(height: kDefaultPadding),
                SizedBox(
                  width: double.infinity,
                  child: CupertinoButton.filled(
                    key: const ValueKey<String>('filtered_picker_button'),
                    padding: const EdgeInsets.symmetric(
                      horizontal: kDefaultPadding,
                    ),
                    onPressed: () => showCountryPicker(
                      context: context,
                      isScrollControlled: false,
                      // Can be used to exclude one ore more country
                      // from the countries list. Optional.
                      filter: kFilteredCountries,
                      // Shows phone code before the country name. Optional.
                      showPhoneCode: true,
                      onSelect: onSelect,
                    ),
                    child: const Text('Show filtered picker'),
                  ),
                ),

                // --- Withe space --- //
                const _WhiteSpaceBox(),
              ],
            ),
          ),
        ),
      );
}


/// CountryPickerPreviewStateMixin.
///
/// Provide:
///
/// - [controller] - phone controller.
/// - [selected] - selected country.
/// - [country] - selected country name.
/// - [countryCode] - selected country code.
/// - [countryFlag] - selected country flag.
/// - [mask] - selected country mask.
/// - [completedPhoneNumber] - completed phone number.
/// - [onSelect] - select the country.
/// - [onSubmit] - submit the form.
///
/// {@macro county_picker_form_preview}
mixin CountryPickerPreviewStateMixin<T extends StatefulWidget> on State<T> {
  String? _phone = '+7 888 123 4567'; // ignore: prefer_final_fields

  /// Phone controller
  late final TextEditingController controller;

  /// Country input formater
  late final CountryInputFormatter formater;

  /// Selected country
  late ValueNotifier<Country> selected;

  /// Snackbar manager
  ScaffoldMessengerState? _messenger;

  /// Selected country
  Country get _selectedCountry => selected.value;

  /// Completed phone number
  String? get completedPhoneNumber =>
      '+${_selectedCountry.phoneCode}${controller.text.replaceAll(" ", "")}';

  @override
  void initState() {
    super.initState();
    final initialCountry = Country.mock();

    controller = TextEditingController();
    controller.addListener(_onPhoneChanged);

    formater = CountryInputFormatter(
      mask: initialCountry.mask,
      filter: {'0': RegExp('[0-9]')},
    );

    selected = ValueNotifier(initialCountry);
    selected.addListener(_onSelectedChanged);

    // If the controller has an initial value
    if (_phone != null && _phone!.isNotEmpty) {
      final oldValue = controller.value;
      var text = _phone ?? '';

      // Check if the phone code is not removed from the text
      if (text.startsWith('+')) {
        text = text.replaceFirst('+${selected.value.phoneCode} ', '');
      }

      controller.text = formater.maskText(text);

      // Apply formatting to the new value
      formater.formatEditUpdate(oldValue, controller.value);

      // Update the cursor position
      controller.selection = TextSelection.collapsed(
        offset: controller.text.length,
      );
    }
  }

  @override
  void didChangeDependencies() {
    super.didChangeDependencies();
    _messenger = ScaffoldMessenger.maybeOf(context);
  }

  @override
  void dispose() {
    controller
      ..removeListener(_onPhoneChanged)
      ..dispose();
    selected
      ..removeListener(_onSelectedChanged)
      ..dispose();
    super.dispose();
  }

  void _onPhoneChanged() {
    if (!mounted) return;
    if (controller.text == formater.getMaskedText()) return;
    final phone = '+${selected.value.phoneCode} ${controller.text}';
    dev.log('phone: $phone');
    // Update the external controller if it is present
    // widget.controller?.value = phone;
  }

  void _onSelectedChanged() {
    if (!mounted) return;

    // Check if the mask is present
    final mask = selected.value.mask;
    if (mask == null || mask.isEmpty) return;

    // Update the formatter mask
    formater.updateMask(mask: mask);

    // Format the current text in the controller after changing the mask
    final oldValue = controller.value;
    controller.text = formater.maskText(controller.text);
    formater.formatEditUpdate(oldValue, controller.value);
  }

  /// Select the country.
  void onSelect(Country newCountry) {
    dev.log('Selected country $newCountry');
    controller.clear();
    selected.value = newCountry;
  }

  /// Submit the form.
  void onSubmit({String? phone}) {
    HapticFeedback.heavyImpact().ignore();
    _messenger
      ?..clearSnackBars()
      ..showSnackBar(
        SnackBar(
          backgroundColor: CupertinoDynamicColor.resolve(
            CupertinoColors.systemGreen,
            context,
          ),
          content: Text(
            'PHONE: ${phone ?? completedPhoneNumber}',
            style: Theme.of(context)
                .textTheme
                .bodyMedium
                ?.copyWith(color: CupertinoColors.white),
          ),
        ),
      );
  }
}


/// {@macro county_picker_form_preview}
class _WhiteSpaceBox extends StatelessWidget {
  /// {@macro county_picker_form_preview}
  const _WhiteSpaceBox({
    super.key, // ignore: unused_element
  });

  @override
  Widget build(BuildContext context) {
    if (MediaQuery.of(context).viewPadding.bottom == 0)
      return const SizedBox(height: kToolbarHeight);
    else
      return const SizedBox(height: kDefaultPadding);
  }
}

```