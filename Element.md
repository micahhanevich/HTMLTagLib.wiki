Represents a generic HTML element. Used to make dynamic page generation in-code easily applicable to a [bottle](https://bottlepy.org/docs/dev/) webpage. Used as the base class for more advanced / specialized objects of this type.

## General Attributes

All Attributes here are inherited by all HTML Tag Classes in this library. ``tag`` and ``end_tag`` are handled silently in the background for each Object, while ``attr`` and ``html`` are general override options available to users.

|Attribute|Type|Description|
|------|------------|---|
|tag|Str|Type of HTML Tag|
|attr|Dict|Dictionary of attribute choices for the Element. (default: None)|
|html|Str|Str to override object's generated HTML value. Does not update the rest <br>of the object to reflect HTML str. (default: None)|
|end_tag|Bool|Whether to generate a terminating tag. Ex: \</div> (default: True)|

## Methods

All Methods here are inherited by all HTML Tag Classes in this library.

|Method|Params|ReturnType|Description|
|--------------|--|--------|--|
|_gen_html|_None_|_None_|Loops through the object's attributes and children, formats <br>them into html, and sets self._html equal to the calculated string.|
|reload|_None_|_None_|Updates the object's HTML. Usable as an easy-to-overwrite <br>public call to _gen_html.|
|set_items|value: list|Element|Sets the self._items array to a value, then updates _html.|
|add_item|item: any|Element|Appends an item onto self.items, then updates _html.|
|add_items|value: Iterable|Element|Appends a list of values onto self.items, then updates _html.|
