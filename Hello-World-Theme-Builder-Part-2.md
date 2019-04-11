Like the previous example we'll add a new property to the ShortPoint Theme Builder and handle its changes from javascript.

### Add a new property to theme builder
---

1. Go to `branding\metadata\categories\header` inside `shortpoint-inserter` folder and edit the file `logo.js`, which contains the definition of all the property under Header -> Logo inside our theme builder.

2. Put inside that file the following code
	
```js
new field()
	.name('logo-circular-crop')
	.label('Logo Circular Crop')
	.typeBoolean()
	.get()
```
> Which describes a new property named `logo-circular-crop`, of the type Boolean.

3. This newly added property will make the logo circular.
To handle this from javascript navigate to `branding\themes\seattle` inside the folder `shortpoint-adapters` and put the following code in `theme.js` inside `create` function:

```js
this.onUpdate('logo-circular-crop', this.updateLogoCircularCropping, this);
```
Scroll down and add the following code:

```js
updateLogoCircularCropping: function (crop) {
	if (crop && !this.$logoImg.parent().hasClass('circularCrop')) {
		this.$logoImg.wrap('<div class="circularCrop"></div>')
	}
	else if (!crop && this.$logoImg.parent().hasClass('circularCrop')) { this.$logoImg.unwrap(); }
},
```
Navigate to `branding\themes\seattle\top-bar-header` and define the class `circularCrop` inside the file `logo.css`

```css
.circularCrop {
  width: 60px;
  height: 60px;
  border-radius: 50%;
  overflow: hidden;
  display: inline-flex;
}
```

