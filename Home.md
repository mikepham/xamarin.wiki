# Xamarin.Forms Libraries

## Setting up your project
1. Create a typical Xamarin.Forms Android project.
2. Install the [AppCompat](https://www.nuget.org/packages/NativeCode.Mobile.AppCompat/) package.
3. Replace the MainActivity base class with AppCompatFormsApplicationActivity.
4. Optionally install the [AppCompat Renderers](https://www.nuget.org/packages/NativeCode.Mobile.AppCompat.Renderers/) package.

## Utilities
- Font and Typeface caching via [Xamarin Forms Labs](https://github.com/XLabs/Xamarin-Forms-Labs).
- Common EventListeners that can be used passing in lambdas as callbacks when wiring up Android listeners. Currently, only the OnClickListener is provided.
- Common ImageSource conversion and resizing extensions.
- [InflateViewRenderer](https://github.com/mikepham/xamarin/blob/master/src/NativeCode.Mobile.AppCompat/InflateViewRenderer.cs) that allows inflating custom controls via layouts and using them as part of a Xamarin.Forms renderer.