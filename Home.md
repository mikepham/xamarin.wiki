# Xamarin.Forms Libraries

## Project Goal
The goal of the project is to bring native Material Design elements to Xamarin.Forms on Android. As such, new widgets will be created where appropriate along with replacing existing widgets with their AppCompat counterparts. We want to strive for the following tenants:

- Should be a drop-in replacement with minimal setup code in the app.
- Only replace existing controls that have an AppCompat version.
- Only enable native Material Design elements where appropriate.
- Try to keep from modifying existing Xamarin.Forms behaviors. It should work the same whether the package is installed or not.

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