The purpose of this example is to add a new property to the ShortPoint Theme Builder and handle its changes from CSS.

### Add a new property to theme builder
---

1. Go to `branding\metadata\categories\header` inside `shortpoint-inserter` folder and edit the file `logo.js`, which contains the definition of all the property under Header -> Logo inside our theme builder.

2. Put inside that file the following code
	
```js
new field()
	.name('logo-hue-rotate')
	.label('Logo Hue Rotate')
	.typeRangeSlider()
	.config({
		min: 0,
		max: 360,
		step: 2,
		className: 'sp-inserter-widget-dimension-compact spi-ui-range-input-compact'
	})
```
> Which describes a new property named `logo-hue-rotate`, of the type range slider from 0 to 360.

3. This newly added property should change our logo hue by the same degree of the slider's value, to do this we should navigate to `branding\themes\seattle\top-bar-header` inside the folder `shortpoint-adapters` and put the following code inside `logo.css`:

```css
@if $logo-hue-rotate != null {
	#DeltaSiteLogo img{ 
	filter:hue-rotate(calc( $logo-hue-rotate * 1deg ));
	}
}
```


