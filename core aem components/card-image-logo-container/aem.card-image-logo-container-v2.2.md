{

&nbsp; "title": "aemcard-image-logo-container-v2",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "wrapper": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "display-options": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "webtabs": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webtabs"

&nbsp;   },

&nbsp;   "webcarousel": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "items": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "card-image-logo-v2": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "card-image-logo-v2"

&nbsp;   },

&nbsp;   "webpagination-condensed": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webpagination-condensed"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "display-options": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "": {

&nbsp;     "type": "string",

&nbsp;     "default": "1+",

&nbsp;     "enum": \[

&nbsp;       "1",

&nbsp;       "2",

&nbsp;       "2+",

&nbsp;       "3",

&nbsp;       "3+",

&nbsp;       "4",

&nbsp;       "4+",

&nbsp;       "5",

&nbsp;       "5+",

&nbsp;       "1+"

&nbsp;     ]

&nbsp;   },

&nbsp;   "breakpoint": {

&nbsp;     "type": "string",

&nbsp;     "default": "desktop-md (1280-1439)",

&nbsp;     "enum": \[

&nbsp;       "mobile (320-767)",

&nbsp;       "tablet (768-1023)",

&nbsp;       "desktop-sm (1024-1279)",

&nbsp;       "desktop-md (1280-1439)"

&nbsp;     ]

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "# columns on desktop-md=1, # items=1+, breakpoint=desktop-md (1280-1439)",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "wrapper"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "width": 1340,

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/withinSection/2xl",

&nbsp;         "paddingLeft": "breakpoints/wel/sem/sizing/grid/margins",

&nbsp;         "paddingRight": "breakpoints/wel/sem/sizing/grid/margins"

&nbsp;       }

&nbsp;     },

&nbsp;     "wrapper": {

&nbsp;       "parent": "root",

&nbsp;       "children": \[

&nbsp;         "display-options",

&nbsp;         "webcarousel"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/lg"

&nbsp;       }

&nbsp;     },

&nbsp;     "display-options": {

&nbsp;       "parent": "wrapper",

&nbsp;       "children": \[

&nbsp;         "webtabs"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "primaryAxisAlignItems": "MAX",

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/xl"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/display-options"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "webtabs": {

&nbsp;       "parent": "display-options",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "more-tabs": "false",

&nbsp;         "tabs": "1745250923",

&nbsp;         "left-button": "false",

&nbsp;         "right-button": "false",

&nbsp;         "truncation": "true",

&nbsp;         "align": "flex-start",

&nbsp;         "display": "inline"

&nbsp;       }

&nbsp;     },

&nbsp;     "webcarousel": {

&nbsp;       "parent": "wrapper",

&nbsp;       "children": \[

&nbsp;         "items",

&nbsp;         "webpagination-condensed"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/stack/lg"

&nbsp;       }

&nbsp;     },

&nbsp;     "items": {

&nbsp;       "parent": "webcarousel",

&nbsp;       "children": \[

&nbsp;         "card-image-logo-v2",

&nbsp;         "card-image-logo-v2",

&nbsp;         "card-image-logo-v2"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "primaryAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/inline/xl"

&nbsp;       }

&nbsp;     },

&nbsp;     "card-image-logo-v2": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 1212

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "focus": "false",

&nbsp;         "breakpoint": "desktop-md-1280-1439"

&nbsp;       }

&nbsp;     },

&nbsp;     "webpagination-condensed": {

&nbsp;       "parent": "webcarousel",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "counter": "true",

&nbsp;         "step": "1-4",

&nbsp;         "size": "md",

&nbsp;         "align": "right",

&nbsp;         "loop": "false"

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "# columns on desktop-md=1, # items=1+, breakpoint=tablet (768-1023)",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "tablet (768-1023)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 768,

&nbsp;           "counterAxisAlignItems": "MIN"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-tabs": "false",

&nbsp;           "left-button": "false",

&nbsp;           "right-button": "true"

&nbsp;         }

&nbsp;       },

&nbsp;       "card-image-logo-v2": {

&nbsp;         "propConfigurations": {

&nbsp;           "focus": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "# columns on desktop-md=1, # items=1+, breakpoint=desktop-sm (1024-1279)",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-sm (1024-1279)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 1024,

&nbsp;           "counterAxisAlignItems": "MIN"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-tabs": "false",

&nbsp;           "left-button": "false",

&nbsp;           "right-button": "true"

&nbsp;         }

&nbsp;       },

&nbsp;       "card-image-logo-v2": {

&nbsp;         "propConfigurations": {

&nbsp;           "focus": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "# columns on desktop-md=1, # items=1, breakpoint=desktop-md (1280-1439)",

&nbsp;     "configuration": {

&nbsp;       "# items": "1"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "counterAxisAlignItems": "MIN"

&nbsp;         }

&nbsp;       },

&nbsp;       "wrapper": {

&nbsp;         "children": \[

&nbsp;           "display-options",

&nbsp;           "items"

&nbsp;         ]

&nbsp;       },

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-tabs": "false",

&nbsp;           "left-button": "false",

&nbsp;           "right-button": "true"

&nbsp;         }

&nbsp;       },

&nbsp;       "items": {

&nbsp;         "parent": "wrapper",

&nbsp;         "children": \[

&nbsp;           "card-image-logo-v2"

&nbsp;         ]

&nbsp;       },

&nbsp;       "card-image-logo-v2": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FILL"

&nbsp;         },

&nbsp;         "propConfigurations": {

&nbsp;           "focus": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[

&nbsp;   {

&nbsp;     "breakpoint": "mobile (320-767)"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "2"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "2+"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "3"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "3+"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "4"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "4+"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "5"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "5+"

&nbsp;   },

&nbsp;   {

&nbsp;     "# columns on desktop-md": "2"

&nbsp;   },

&nbsp;   {

&nbsp;     "# columns on desktop-md": "3"

&nbsp;   },

&nbsp;   {

&nbsp;     "# columns on desktop-md": "4"

&nbsp;   },

&nbsp;   {

&nbsp;     "# columns on desktop-md": "5"

&nbsp;   }

&nbsp; ]

}

