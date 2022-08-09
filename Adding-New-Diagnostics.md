**Note:** This page outlines the current process for adding a new RDT, but is subject to change. 

# Overview

This page outlines adding a new diagnostic test to the toolkit, including the associated connections with other modules or components. 

The high level process consists of
* Registering the test in the diagnostics repository
* Adding media support folios
* Connecting toolkit modules

You can follow along with a sample [test addition pull request](https://github.com/dimagi/rd-toolkit/pull/56) to see these instructions in action.

## Repository Registration

The available set of diagnostics and the internal coding for their results is managed in the [DiagnosticsRepository](https://github.com/dimagi/rd-toolkit/blob/master/app/src/main/java/org/rdtoolkit/model/diagnostics/DiagnosticsRepository.kt). To add your test, you will want to update the set of [BootstrappedDiagnostics](https://github.com/dimagi/rd-toolkit/blob/master/app/src/main/java/org/rdtoolkit/model/diagnostics/BootstrappedDiagnostics.kt) by creating a Concrete Test Profile for your new test and adding the profile to the returned set of indexed tests.

Registering a test will require the following details:
* A unique `Test Profile ID` for this specific RDT
* A human readable name for the test (generally from the manufacturer)
* The set of diagnostic results which can be identified by the test
* The amount of time that the test takes to resolve (IE: time after the sample is added until it should be read)
  * This is recorded in seconds
* [Optional] The "Validity" window during which the result should be read
** This is recorded in seconds as a timeout after which the test shouldn't be read
  * IE: If a test takes 10 minutes to resolve and is valid for 5 minutes afterwards, the validity time to record is 15 minutes. 
* A set of tags associated with the test, which can be used to filter its availability
  * Currently you can generally just set the tags to `"real"`
* [Optional] A cropped photo of the physical test media to display to the user for confirmation

### Diagnostic Results

It is likely that there is already a diagnostic result in the system for your test, like `Malaria: P. falciparum`. If not, you will need to create a profile for your test result following the examples in the boostrapped diagnostics

### Test Photo

When selecting an RDT in the app, users will see a sample photo (when available) of the physical media for the test cassette (or other package) to confirm that they have selected the right test.

These photos should
* Display only the cassette or other media for differentiating purposes
  * Photos should have no internal margins if possible, or as small as possible
* Be in a landscape display format
* Display the test in the orientation that the user is expected to record it
* Ideally have a transparent background

To configure this, you should add your image to the android drawable resources, next to the other `sample_<rdt>` drawables, and then include the resource  id as part of the test profile. If you follow the pattern of the other samples, the resource id is the same as the name of the file without the extension, so `sample_panaceatech_pf_pv.jpg` would have the resource id `sample_panaceatech_pf_pv`.

## Media Support Folios

The toolkit provides users with a place to access instructions for your RDT and any job aids in explaining how to interpret the outcome.

These are registered as `folio` types within the toolkit, consisting of translatable paginated text and images. 

### Creating and Registering a Folio

It's recommended that you follow the pattern for other registered media in the [application assets](https://github.com/dimagi/rd-toolkit/tree/master/app/src/main/assets/bootstrapped), copying one of the high level folders here and renaming for your test is the easiest way to get started.

To make your folio contents available, you can add them to the list of [Static Pamphlets](https://github.com/dimagi/rd-toolkit/blob/master/app/src/main/java/org/rdtoolkit/model/diagnostics/StaticPamphlets.kt), referring to the asset directory for the folio and its media. 

The folios are indexed by the `Test Profile ID` that you created in the first phase of registering a new test, and their function in the app. The `reference` category is for the process of performing the test and the `interpret` category is for job aids interpreting the test outcome.

### Folio Contents and iteration

Folio text and media are meant to be displayed in a somewhat flexible format, but it's advised that you follow some general conventions in how you paginate text and add media

* Folio image files should be either square or landscape aspect ratios
  * Square files should be 600x600 pixels
  * Landscape files should be 600 pixels wide
  * Image files should have backgrounds, and include their own 5-20% buffer
* Avoiding mixing too many different orientations of images. It is better to have 3 600x350 resolution images than images with 310, 350, and 315 pixels.
* Text should be paginated and grouped semantically. If multiple steps or concepts are included in the same page, they should be related to the same actions
* Generally, if an image is present one or two steps at most should be present on a page.
  * Images can be repeated on multiple pages to contextualize steps
* If an image isn't present on a page, multiple steps can be included but they should include newlines and clear step delineations

It's recommended that as you add steps and update folio contents, you perform regular builds and push to a representative screen to review. It is strongly recommended that text be split up as much as possible to provide comfortable breathing room for different screen sizes, or different translations. The toolkit will resize text to some degree for flexibility, but this should be the exception and not the baseline.

**Tip:** While iterating on your folio contents, you can unpackage any zipped files and replace references to `ZipStreamFolioContext` with reference to the asset folder instead. It's recommended that you re-zip the resulting folio, however, for ease of portability.

## Component Registration

The toolkit will need to be configured with any internal components (classifiers, capture protocols, etc) that are relevant.

The most common component to be registered is the `WindowCaptureComponent` which captures a cropped image of a test. To ensure this component is used for your test, you will need to add the new `Test Profile ID` to the [Component Manifest](https://github.com/dimagi/rd-toolkit/blob/master/app/src/main/java/org/rdtoolkit/component/capture/WindowCaptureComponent.kt), providing the aspect ratio of the capture reticle. 