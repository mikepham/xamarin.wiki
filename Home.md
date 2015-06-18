# Xamarin.Forms Libraries

## Project Goal
The goal of the project is to bring native [Material Design](https://www.google.com/design/spec/material-design/introduction.html) elements to Xamarin.Forms on Android. As such, new widgets will be created where appropriate along with replacing existing widgets with their AppCompat counterparts. We want to strive for the following tenents:

- Everything should be a drop-in replacement with a minimal amount of code setup as possible. If additional configuration is needed, it should be debated before implementing it.
- We want to re-use existing Xamarin.Forms infrastructure where possible. In other words, a Button should still be a normal Xamarin.Forms Button in XAML, but rendered with an AppCompatButton behind the scenes. Note that behaviors should not change. A MasterDetailPage should still act the same even with the new look and feel.
- We want to enable new Material Design widgets that might not be truly cross-platform. Developers that use the framework should be aware of which controls are not compatible across platforms as there is no equivalent idiom.


### Setting up your project
1. Create a typical Xamarin.Forms Android project.
2. Install the [AppCompat](https://www.nuget.org/packages/NativeCode.Mobile.AppCompat/) package.
3. Replace the MainActivity base class with AppCompatFormsApplicationActivity.
4. Optionally install the [AppCompat Renderers](https://www.nuget.org/packages/NativeCode.Mobile.AppCompat.Renderers/) package.

### Utilities
- Font and Typeface caching via [Xamarin Forms Labs](https://github.com/XLabs/Xamarin-Forms-Labs).
- Common EventListeners that can be used passing in lambdas as callbacks when wiring up Android listeners. Currently, only the OnClickListener is provided.
- Common ImageSource conversion and resizing extensions.
- [InflateViewRenderer](https://github.com/mikepham/xamarin/blob/master/src/NativeCode.Mobile.AppCompat/InflateViewRenderer.cs) that allows inflating custom controls via layouts and using them as part of a Xamarin.Forms renderer.