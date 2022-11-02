Represents an HTML [Area](https://www.w3schools.com/tags/tag_area.asp) element; Defines an area inside an image map.

## General Attributes
|Attribute|Type|Description|
|------|------------|---|
|attr|Dict|Attributes Dictionary that places items as an attribute in an Element. (default: {})|
|html|Str|Str to override object's generated HTML value. Does not update the rest of the object to reflect HTML str. (default: None)|

## Tag-Specific Attributes
|Attribute|Type|Description|
|------|------------|---|
|[alt](https://www.w3schools.com/tags/att_area_alt.asp)|Str|Specifies an alternate text for the area. Required if the href attribute is present. (default: None)|
|[coords](https://www.w3schools.com/tags/att_area_coords.asp)|Str|Specifies the coordinates of the area. (default: None)|
|[download](https://www.w3schools.com/tags/att_area_download.asp)|Str|Specifies that the target will be downloaded when a user clicks on the hyperlink. (default: None)
|[href](https://www.w3schools.com/tags/att_area_href.asp)|Str|Specifies the hyperlink target for the area. (default: None)|
|[hreflang](https://www.w3schools.com/tags/att_area_hreflang.asp)|Str|Specifies the language of the target URL. (default: None)|
|[media](https://www.w3schools.com/tags/att_area_media.asp)|Str|Specifies what media/device the target URL is optimized for. (default: None)|
|[referrerpolicy](https://www.w3schools.com/tags/att_area_referrepolicy.asp)|Area.ReferrerPolicy|Specifies which referrer information to send with the link. (default: None)|
|[rel](https://www.w3schools.com/tags/att_area_rel.asp)|Area.Rel|Specifies the relationship between the current document and the target URL. (default: None)|
|[shape](https://www.w3schools.com/tags/att_area_shape.asp)|Area.Shape|Specifies the shape of the area. (default: None)|
|[target](https://www.w3schools.com/tags/att_area_target.asp)|Area.Target|Specifies where to open the target URL. (default: None)|
|[HTMLtype](https://www.w3schools.com/tags/att_area_type.asp)|Str|Specifies the media type of the target URL. (default: None)|

## Tag-Specific Enums


### [ReferrerPolicy](https://www.w3schools.com/tags/att_area_referrepolicy.asp)
|Name|Type|Value|
|--|--|--|
|NO_REFERRER|Str|no-referrer|
|NO_REFERRER_DOWNGRADE|Str|no-referrer-when-downgrade|
|ORIGIN|Str|origin|
|ORIGIN_CROSS_ORIGIN|Str|origin-when-cross-origin|
|SAME_ORIGIN|Str|same-origin|
|STRICT_ORIGIN_CROSS_ORIGIN|Str|strict-origin-when-cross-origin|
|UNSAFE_URL|Str|unsafe-url|

### [Rel](https://www.w3schools.com/tags/att_area_rel.asp)
|Name|Type|Value|
|--|--|--|
|ALTERNATE|Str|alternate|
|AUTHOR|Str|author|
|BOOKMARK|Str|bookmark|
|HELP|Str|help|
|LICENSE|Str|license|
|NEXT|Str|next|
|NOFOLLOW|Str|nofollow|
|NOREFERRER|Str|noreferrer|
|PREFETCH|Str|prefetch|
|PREV|Str|prev|
|SEARCH|Str|search|
|TAG|Str|tag|

### [Shape](https://www.w3schools.com/tags/att_area_shape.asp)
|Name|Type|Value|
|--|--|--|
|DEFAULT|Str|default|
|RECTANGLE|Str|rect|
|CIRCLE|Str|circle|
|POLYGON|Str|poly|


### [Target](https://www.w3schools.com/tags/att_area_target.asp)
|Name|Type|Value|
|--|--|--|
|BLANK|Str|_blank|
|PARENT|Str|_parent|
|SELF|Str|_self|
|TOP|Str|_top|