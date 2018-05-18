# Basic implementation
The example is available in the folder [Sample.MvvmCross](https://github.com/kvandake/friendly-locale/tree/master/Sample.MvvmCross).

### 1. Copy and paste the class [MvxYamlLocalization](https://github.com/kvandake/friendly-locale/blob/master/MvvmCross.Plugins/YamlLocalization/MvxYamlTextProvider.cs).

### 2. Create an instance of the class **MvxYamlLocalization** in [App.cs](https://www.mvvmcross.com/documentation/getting-started/mvvmcross-overview#the-app-class).

For example,
```cs
var assemblyConfig = new AssemblyContentConfig(this.GetType().GetTypeInfo().Assembly)
{
  ResourceFolder = "Locales",
  ThrowWhenKeyNotFound = true
};

var textProvider = new MvxYamlTextProvider(assemblyConfig);
Mvx.RegisterSingleton<IMvxTextProvider>(textProvider);
Mvx.RegisterSingleton<IMvxLocalizationProvider>(textProvider);
```
* **assemblyConfig** - All types of settings can be found in [Readme](https://github.com/kvandake/friendly-locale#setup);
* **Mvx.RegisterSingleton<IMvxTextProvider>(textProvider)** - See https://www.mvvmcross.com/documentation/plugins/resxlocalization#resxlocalization
* **Mvx.RegisterSingleton<IMvxLocalizationProvider>(textProvider)** - Custom interface for change locale

### 3. Set current locale in App or Setup classes.
```cs
var localizationProvider = Mvx.Resolve<IMvxLocalizationProvider>();
localizationProvider.ChangeLocale(new CultureInfo("en-US")).Wait();
```

### 4. Register [MvxLanguageConverter](https://www.mvvmcross.com/documentation/plugins/resxlocalization).
Basic register [Setup.cs](https://www.mvvmcross.com/documentation/advanced/customizing-using-App-and-Setup#setupcs) in all(Droid/iOS/UWP) platform projects
```cs
protected override void FillValueConverters(IMvxValueConverterRegistry registry)
{
  base.FillValueConverters(registry);
  registry.AddOrOverwrite("Language", new MvxLanguageConverter());
}
```

### 5. Implement interface [IMvxLocalizedTextSourceOwner](https://github.com/MvvmCross/MvvmCross/blob/master/MvvmCross/Localization/IMvxLocalizedTextSourceOwner.cs) in BaseViewModel.
For example,
```cs
public class BaseViewModel : MvxViewModel, IMvxLocalizedTextSourceOwner
{
  private IMvxLanguageBinder localizedTextSource;

  public virtual IMvxLanguageBinder LocalizedTextSource =>
    this.localizedTextSource ?? (this.localizedTextSource = new MvxLanguageBinder("", this.GetType().Name));
}
```
### 6. Change the Android setup implementation.
In the Setup.cs override method [InitializePrimary](https://github.com/kvandake/friendly-locale/blob/master/Sample.MvvmCross/Sample.MvvmCross/Sample.MvvmCross.Droid/Setup.cs#L40).
```cs
public class Setup : MvxAppCompatSetup
{
  public override void InitializePrimary()
  {
    base.InitializePrimary();
    Mvx.CallbackWhenRegistered<IMvxLanguageBindingParser>(parser =>
    {
      var parserIntance = (MvxLanguageBindingParser) parser;
      parserIntance.DefaultTextSourceName ="LocalizedTextSource";
    });
  }
}
```
Because BaseViewModel implemented [IMvxLocalizedTextSourceOwner](https://github.com/MvvmCross/MvvmCross/blob/master/MvvmCross/Localization/IMvxLocalizedTextSourceOwner.cs). But [MvxLanguageBindingParser.cs](https://github.com/MvvmCross/MvvmCross/blob/master/MvvmCross/Binding/Parse/Binding/Lang/MvxLanguageBindingParser.cs) uses [DefaultTextSourceName="TextSource"](https://github.com/MvvmCross/MvvmCross/blob/master/MvvmCross/Binding/Parse/Binding/Lang/MvxLanguageBindingParser.cs#L21) and IMvxLocalizedTextSourceOwner uses [LocalizedTextSource](https://github.com/MvvmCross/MvvmCross/blob/master/MvvmCross/Localization/IMvxLocalizedTextSourceOwner.cs#L9). Bug in MvvmCross?

### 7. Try use new text provider. It's wonderful.
More information on the [official page](https://www.mvvmcross.com/documentation/plugins/resxlocalization).
#### Android
In the layouts you use [local:MvxLang](https://www.mvvmcross.com/documentation/fundamentals/value-converters#the-mvx-language-valueconverter),
```xml
local:MvxLang="Text Label"
```
#### iOS
In a view,
```cs
var set = this.CreateBindingSet<FirstView, FirstViewModel>();
set.Bind(this).For(v => v.Title).ToLocalizationId("Title");
set.Bind(this.Label).ToLocalizationId("Label");
set.Apply();
```
# Change Locale On Fly

### 8. Change the MvvmCross implementation.
#### Android
Change override method [InitializePrimary](https://github.com/kvandake/friendly-locale/blob/master/Sample.MvvmCross/Sample.MvvmCross/Sample.MvvmCross.Droid/Setup.cs#L40) in the Setup.cs.
```cs
public class Setup : MvxAppCompatSetup
{
  public override void InitializePrimary()
  {
    base.InitializePrimary();
    Mvx.CallbackWhenRegistered<IMvxLanguageBindingParser>(parser =>
    {
      var parserIntance = (MvxLanguageBindingParser) parser;
      parserIntance.DefaultTextSourceName ="LocalizedTextSource";
      parserIntance.DefaultBindingMode = MvxBindingMode.OneWay;
    });
  }
}
```
Because [MvxLanguageBindingParser.cs](https://github.com/MvvmCross/MvvmCross/blob/master/MvvmCross/Binding/Parse/Binding/Lang/MvxLanguageBindingParser.cs) uses [MvxBindingMode.OneTime](https://github.com/MvvmCross/MvvmCross/blob/master/MvvmCross/Binding/Parse/Binding/Lang/MvxLanguageBindingParser.cs#L22). But if you change the language on the fly, you need to trigger a property change.

#### iOS
Add the extension class to MvxFluentBindingDescription.
Original [MvxFluentBindingDescriptionExtensions.cs](https://github.com/MvvmCross/MvvmCross/blob/master/MvvmCross/Binding/BindingContext/MvxFluentBindingDescriptionExtensions.cs) uses [MvxBindingMode.OneTime](https://github.com/MvvmCross/MvvmCross/blob/master/MvvmCross/Binding/BindingContext/MvxFluentBindingDescriptionExtensions.cs#L23), but if you change the language on the fly, you need to trigger a property change.
For example,
```cs
    public static class MvxFluentBindingDescriptionExtensions
    {
        public static MvxFluentBindingDescription<TTarget, TSource> ToFlyLocalizationId<TTarget, TSource>(
            this MvxFluentBindingDescription<TTarget, TSource> bindingDescription,
            string localizationId)
            where TSource : IMvxLocalizedTextSourceOwner
            where TTarget : class
        {
            var valueConverter = Mvx.Resolve<IMvxValueConverterLookup>().Find("Language");
            return bindingDescription.To(vm => vm.LocalizedTextSource)
                .OneWay()
                .WithConversion(valueConverter, localizationId);
        }
    }
```
See the implementation in the [sample project](https://github.com/kvandake/friendly-locale/blob/master/Sample.MvvmCross/Sample.MvvmCross/Sample.MvvmCross.Core/Extensions/MvxFluentBindingDescriptionExtensions.cs).

### 9. Change binding in iOS.
Before
```cs
var set = this.CreateBindingSet<FirstView, FirstViewModel>();
set.Bind(this.Label).ToLocalizationId("Label");
set.Apply();
```
After
```cs
var set = this.CreateBindingSet<FirstView, FirstViewModel>();
set.Bind(this.Label).ToFlyLocalizationId("Label");
set.Apply();
```

### 10. Try change locale on fly!
```cs
class FirstViewModel : BaseViewModel
{
  ...

  async void ChangeLocale()
  {
    var localizationProvider = Mvx.Resolve<IMvxLocalizationProvider>();
    await localizationProvider.ChangeLocale(newCulture);
    this.RaisePropertyChanged(() => this.LocalizedTextSource);
  }
}
```
**Required to write!** 
> You have to use the **this.RaisePropertyChanged(() => this.LocalizedTextSource)**. The properties change depending on localization.

