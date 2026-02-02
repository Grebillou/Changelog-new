{

&nbsp; "title": "aemcard-image-offer-container-v1",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "wrapper": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "webcarousel": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "items": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "item-5": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "card-image-offer-v1"

&nbsp;   },

&nbsp;   "item-1": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "card-image-offer-v1"

&nbsp;   },

&nbsp;   "item-2": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "card-image-offer-v1"

&nbsp;   },

&nbsp;   "item-3": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "card-image-offer-v1"

&nbsp;   },

&nbsp;   "item-4": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "card-image-offer-v1"

&nbsp;   },

&nbsp;   "webpagination-condensed": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webpagination-condensed"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "": {

&nbsp;     "type": "string",

&nbsp;     "default": "3+",

&nbsp;     "enum": \[

&nbsp;       "1",

&nbsp;       "2",

&nbsp;       "3",

&nbsp;       "3+"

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

&nbsp;   "name": "# columns on desktop-md=3, # items=3+, breakpoint=desktop-md (1280-1439)",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "wrapper"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "width": 1340,

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/withinSection/2xl",

&nbsp;         "paddingLeft": "breakpoints/wel/sem/sizing/grid/margins",

&nbsp;         "paddingRight": "breakpoints/wel/sem/sizing/grid/margins"

&nbsp;       }

&nbsp;     },

&nbsp;     "wrapper": {

&nbsp;       "parent": "root",

&nbsp;       "children": \[

&nbsp;         "webcarousel"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/lg"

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

&nbsp;         "item-5",

&nbsp;         "item-1",

&nbsp;         "item-2",

&nbsp;         "item-3",

&nbsp;         "item-4"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "primaryAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/inline/xl"

&nbsp;       }

&nbsp;     },

&nbsp;     "item-5": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 388

&nbsp;       }

&nbsp;     },

&nbsp;     "item-1": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 388

&nbsp;       }

&nbsp;     },

&nbsp;     "item-2": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 388

&nbsp;       }

&nbsp;     },

&nbsp;     "item-3": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 388

&nbsp;       }

&nbsp;     },

&nbsp;     "item-4": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 388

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

&nbsp;     "name": "# columns on desktop-md=3, # items=3+, breakpoint=desktop-sm (1024-1279)",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-sm (1024-1279)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 1024

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "# columns on desktop-md=3, # items=3, breakpoint=desktop-md (1280-1439)",

&nbsp;     "configuration": {

&nbsp;       "# items": "3"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "wrapper": {

&nbsp;         "children": \[

&nbsp;           "items"

&nbsp;         ]

&nbsp;       },

&nbsp;       "items": {

&nbsp;         "parent": "wrapper",

&nbsp;         "children": \[

&nbsp;           "item-1",

&nbsp;           "item-2",

&nbsp;           "item-3"

&nbsp;         ]

&nbsp;       },

&nbsp;       "item-1": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FILL"

&nbsp;         }

&nbsp;       },

&nbsp;       "item-2": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FILL"

&nbsp;         }

&nbsp;       },

&nbsp;       "item-3": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FILL"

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

&nbsp;     "breakpoint": "tablet (768-1023)"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "1"

&nbsp;   },

&nbsp;   {

&nbsp;     "# items": "2"

&nbsp;   },

&nbsp;   {

&nbsp;     "# columns on desktop-md": "1"

&nbsp;   },

&nbsp;   {

&nbsp;     "# columns on desktop-md": "2"

&nbsp;   }

&nbsp; ]

}

