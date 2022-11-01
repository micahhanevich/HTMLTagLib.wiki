# [A](https://www.w3schools.com/tags/tag_a.asp)
Represents an HTML a element;
Defines a hyperlink

## General Attributes
|Attribute|Type|Description|
|------|------------|---|
|attr|Dict|Attributes Dictionary that places items as an attribute in an Element. (default: {})|
|html|Str|Str to override object's generated HTML value. Does not update the rest of the object to reflect HTML str. (default: None)|

## Tag-Specific Attributes
|Attribute|Type|Description|
|------|------------|---|
|[download](https://www.w3schools.com/tags/att_a_download.asp)|Str|Specifies that the target will be downloaded when a user clicks on the hyperlink. (default: None)|
|[href](https://www.w3schools.com/tags/att_a_href.asp)|Str|Specifies the URL of the page the link goes to. (default: None)|
|[hreflang](https://www.w3schools.com/tags/att_a_hreflang.asp)|Str|Specifies the language of the linked document. (default: None)|
|[media](https://www.w3schools.com/tags/att_a_media.asp)|Str|Specifies what media/device the linked document is optimized for. (default: None)|
|[ping](https://www.w3schools.com/tags/att_a_ping.asp)|List[Str]|Specifies a space-separated list of URLs to which, when the link is followed, post requests with the body ping will be sent by the browser (in the background). Typically used for tracking. (default: None)|
|[referrerpolicy](https://www.w3schools.com/tags/att_a_referrepolicy.asp)|A.ReferrerPolicy|Specifies which referrer information to send with the link. (default: None)|
|[rel](https://www.w3schools.com/tags/att_a_rel.asp)|A.Rel|Specifies the relationship between the current document and the linked document. (default: None)|
|[target](https://www.w3schools.com/tags/att_a_target.asp)|A.Target|Specifies where to open the linked document. (default: None)|
|[HTMLtype](https://www.w3schools.com/tags/att_a_type.asp)|Str|Specifies the media type of the linked document (default: None)|

## Tag-Specific Enums


### [ReferrerPolicy](https://www.w3schools.com/tags/att_a_referrepolicy.asp)
|Name|Type|Value|
|--|--|--|
|NO_REFERRER|Str|no-referrer|
|NO_REFERRER_DOWNGRADE|Str|no-referrer-when-downgrade|
|ORIGIN|Str|origin|
|ORIGIN_CROSS_ORIGIN|Str|origin-when-cross-origin|
|SAME_ORIGIN|Str|same-origin|
|STRICT_ORIGIN_CROSS_ORIGIN|Str|strict-origin-when-cross-origin|
|UNSAFE_URL|Str|unsafe-url|


### [Rel](https://www.w3schools.com/tags/att_a_rel.asp)
|Name|Type|Value|
|--|--|--|
|ALTERNATE|Str|alternate|
|AUTHOR|Str|author|
|BOOKMARK|Str|bookmark|
|EXTERNAL|Str|external|
|HELP|Str|help|
|LICENSE|Str|license|
|NEXT|Str|next|
|NOFOLLOW|Str|nofollow|
|NOREFERRER|Str|noreferrer|
|NOOPENER|Str|noopener|
|PREV|Str|prev|
|SEARCH|Str|search|
|TAG|Str|tag|


### [Target](https://www.w3schools.com/tags/att_a_target.asp)
|Name|Type|Value|
|--|--|--|
|BLANK|Str|_blank|
|PARENT|Str|_parent|
|SELF|Str|_self|
|TOP|Str|_top|