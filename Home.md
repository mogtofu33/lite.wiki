# Drupal Lite module fork description

This module is based on [Drupal Lite](https://www.drupal.org/project/lite) module, adding more features.

See https://www.drupal.org/project/lite/issues/2908427

It implement the Ckeditor LoopIndex Track Changes plugin.

## New features

* Move Lite code processing to a Text format filter (so changes can be viewed)
* Remove libraries_api dependency, currently still in dev and not stable enough
* Add Lite text format settings to manage starting status
* Add permissions to toggle/resolve globally or by text formats
* Add more colors to track changes (up to 10)
* Add Tooltip template customisation and translation support
* Add Content moderation support
* Enforce Lite 1.2.28: Lite 1.2.30 with image insert / paste throw Uncaught TypeError: c is not a function
* Add Readme and help to improve documentation
* Fix code standards

## Known issues

Lite 1.2.30 can cause an issue with images or copy/paste, see
* https://www.drupal.org/node/2907869

If an image is added without any text it should be not tracked.

If image caption is enable, the image will not be tracked.