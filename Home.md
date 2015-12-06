Welcome to the Android-Color-Picker wiki!

Android Color Picker is a simple way to pick an RGB color.

![Sample](https://github.com/omaflak/Android-Color-Picker/blob/master/Screenshot.png)

### HOW TO USE

1) Add the required XML code

`    <me.aflak.colorpicker.ColorPicker`
        `android:id="@+id/main_colorPicker"`
        `android:layout_width="match_parent"`
        `android:layout_height="wrap_content"/>`

2) In your MainActivity (or whatever)

`        ColorPicker cp = (ColorPicker) findViewById(R.id.main_colorPicker);`
 
        `button.setOnClickListener(new View.OnClickListener() {`
            `@Override`
            `public void onClick(View view) {`
                `ColorPicker.RGB rgb = cp.getRGBColor();`
                `String text = cp.getHexColor()+" : "+rgb.R + " " + rgb.G + " " + rgb.B;`
                `Toast.makeText(MainActivity.this, text, Toast.LENGTH_SHORT).show();`
            `}`
        `});`

3) DONE ;-)