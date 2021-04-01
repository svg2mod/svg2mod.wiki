Welcome to the svg2mod wiki!

Svg2Mod library functionality is being actively worked on to improve use. If you would like to see a feature please open an non-duplicate issue.


Example usage:
```python
from svg2mod import svg2mod, svg

# mod is the kicad footprint writer class
mod = svg2mod.Svg2ModExportPretty(precision=1)
# t is an svg Text element
t = svg.Text()

# This will add the t element to the default layer F.SilkS
mod.add_svg_element(t)

t.set_font(font="DejaVu Sans", italic=False, bold=True)
# Add multiline text
t.add_text("Hello,")
t.add_text("World", origin=svg.Point(0,15))
# This needs to be called to convert raw text to useable path elements
t.convert_to_path()


mod.write()

# Print kicad footprint text created by running mod.write()
print(mod.raw_file_data)
```