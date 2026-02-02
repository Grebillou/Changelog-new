{

&nbsp; "title": "aemcallout-product-container-v3",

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

&nbsp;   "webbutton": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webbutton"

&nbsp;   },

&nbsp;   "filters": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "webtabs": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webtabs"

&nbsp;   },

&nbsp;   "webfilters-chips": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webfilters-chips"

&nbsp;   },

&nbsp;   "webcarousel": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "items": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "callout-hotel-v3": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "callout-hotel-v3"

&nbsp;   },

&nbsp;   "webpagination-condensed": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webpagination-condensed"

&nbsp;   },

&nbsp;   "catalog": {

&nbsp;     "type": "container",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), # col=2, display=grid"

&nbsp;   },

&nbsp;   "grid": {

&nbsp;     "type": "container",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), # col=2, display=grid"

&nbsp;   },

&nbsp;   "webpagination-default": {

&nbsp;     "type": "instance",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), # col=2, display=grid",

&nbsp;     "instanceOf": "webpagination-default"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "pagination": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "display-options": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "callout-type": {

&nbsp;     "type": "string",

&nbsp;     "default": "13198:148521"

&nbsp;   },

&nbsp;   "breakpoint": {

&nbsp;     "type": "string",

&nbsp;     "default": "mobile (320-767)",

&nbsp;     "enum": \[

&nbsp;       "mobile (320-767)",

&nbsp;       "tablet (768-1023)",

&nbsp;       "desktop-sm (1024-1279)",

&nbsp;       "desktop-md (1280-1439)"

&nbsp;     ]

&nbsp;   },

&nbsp;   "": {

&nbsp;     "type": "string",

&nbsp;     "default": "2",

&nbsp;     "enum": \[

&nbsp;       "2",

&nbsp;       "3",

&nbsp;       "4"

&nbsp;     ]

&nbsp;   },

&nbsp;   "display": {

&nbsp;     "type": "string",

&nbsp;     "default": "carousel",

&nbsp;     "enum": \[

&nbsp;       "carousel",

&nbsp;       "grid"

&nbsp;     ]

&nbsp;   },

&nbsp;   "tabs": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "chips": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "4-callouts": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "3-callouts": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "2-callouts": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "show-map": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "6-callouts": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "breakpoint=mobile (320-767), # col=2, display=carousel",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "wrapper"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "width": 375,

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "VERTICAL",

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

&nbsp;         "maxWidth": 735,

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/stack/sm"

&nbsp;       }

&nbsp;     },

&nbsp;     "display-options": {

&nbsp;       "parent": "wrapper",

&nbsp;       "children": \[

&nbsp;         "webbutton",

&nbsp;         "filters"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/xl"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/display-options"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "webbutton": {

&nbsp;       "parent": "display-options",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/primary",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "left-icon": "18234176753",

&nbsp;         "right-icon": "1825047314",

&nbsp;         "label": "show-map",

&nbsp;         "size": "md",

&nbsp;         "function": "secondary",

&nbsp;         "state": "default"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/-> show-map"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "filters": {

&nbsp;       "parent": "display-options",

&nbsp;       "children": \[

&nbsp;         "webtabs",

&nbsp;         "webfilters-chips"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/xl"

&nbsp;       }

&nbsp;     },

&nbsp;     "webtabs": {

&nbsp;       "parent": "filters",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "more-tabs": "false",

&nbsp;         "tabs": "1745250923",

&nbsp;         "left-button": "false",

&nbsp;         "right-button": "true",

&nbsp;         "truncation": "true",

&nbsp;         "align": "flex-start",

&nbsp;         "display": "inline"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/-> tabs"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "webfilters-chips": {

&nbsp;       "parent": "filters",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "chips": "1593432",

&nbsp;         "truncation": "true",

&nbsp;         "more-chips": "false",

&nbsp;         "right": "true",

&nbsp;         "left": "false",

&nbsp;         "align": "flex-start"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/-> chips"

&nbsp;         }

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

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/stack/xs"

&nbsp;       }

&nbsp;     },

&nbsp;     "items": {

&nbsp;       "parent": "webcarousel",

&nbsp;       "children": \[

&nbsp;         "callout-hotel-v3",

&nbsp;         "callout-hotel-v3"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/inline/sm"

&nbsp;       }

&nbsp;     },

&nbsp;     "callout-hotel-v3": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 327

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "mainComponent": {

&nbsp;           "$ref": "#/props/callout-type"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "webpagination-condensed": {

&nbsp;       "parent": "webcarousel",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "step": "1-2",

&nbsp;         "counter": "true",

&nbsp;         "size": "md",

&nbsp;         "align": "right",

&nbsp;         "loop": "false"

&nbsp;       }

&nbsp;     },

&nbsp;     "catalog": {

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/xl"

&nbsp;       }

&nbsp;     },

&nbsp;     "grid": {

&nbsp;       "styles": {

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutWrap": "WRAP",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/sizing/grid/gutter",

&nbsp;         "counterAxisSpacing": "breakpoints/wel/sem/sizing/grid/gutter"

&nbsp;       }

&nbsp;     },

&nbsp;     "webpagination-default": {

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "breakpoint": "mobile-320-767"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/pagination"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), # col=2, display=grid",

&nbsp;     "configuration": {

&nbsp;       "display": "grid"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "wrapper": {

&nbsp;         "children": \[

&nbsp;           "display-options",

&nbsp;           "catalog"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "minWidth": 288

&nbsp;         }

&nbsp;       },

&nbsp;       "webbutton": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-tabs": "false",

&nbsp;           "left-button": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webfilters-chips": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-chips": "true",

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "catalog": {

&nbsp;         "parent": "wrapper"

&nbsp;       },

&nbsp;       "grid": {

&nbsp;         "parent": "catalog"

&nbsp;       },

&nbsp;       "callout-hotel-v3": {

&nbsp;         "parent": "grid",

&nbsp;         "styles": {

&nbsp;           "visible": false

&nbsp;         },

&nbsp;         "propReferences": {

&nbsp;           "visible": {

&nbsp;             "$ref": "#/props/+2 callouts"

&nbsp;           }

&nbsp;         }

&nbsp;       },

&nbsp;       "webpagination-default": {

&nbsp;         "parent": "catalog"

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), # col=3, display=carousel",

&nbsp;     "configuration": {

&nbsp;       "# col": "3"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "webbutton": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-tabs": "false",

&nbsp;           "left-button": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webfilters-chips": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-chips": "true",

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), # col=4, display=carousel",

&nbsp;     "configuration": {

&nbsp;       "# col": "4"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "webbutton": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-tabs": "false",

&nbsp;           "left-button": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webfilters-chips": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-chips": "true",

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=tablet (768-1023), # col=2, display=carousel",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "tablet (768-1023)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 768,

&nbsp;           "maxWidth": 1023

&nbsp;         }

&nbsp;       },

&nbsp;       "wrapper": {

&nbsp;         "styles": {

&nbsp;           "minWidth": 704,

&nbsp;           "maxWidth": 959

&nbsp;         }

&nbsp;       },

&nbsp;       "webbutton": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "tabs": "1745255441",

&nbsp;           "left-button": "false",

&nbsp;           "more-tabs": "false",

&nbsp;           "truncation": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webfilters-chips": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-chips": "true",

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "items": {

&nbsp;         "children": \[

&nbsp;           "callout-hotel-v3",

&nbsp;           "callout-hotel-v3",

&nbsp;           "callout-hotel-v3"

&nbsp;         ]

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-sm (1024-1279), # col=2, display=carousel",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-sm (1024-1279)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 1024

&nbsp;         }

&nbsp;       },

&nbsp;       "wrapper": {

&nbsp;         "styles": {

&nbsp;           "minWidth": 960,

&nbsp;           "maxWidth": 1152

&nbsp;         }

&nbsp;       },

&nbsp;       "display-options": {

&nbsp;         "children": \[

&nbsp;           "filters",

&nbsp;           "webbutton"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "layoutMode": "HORIZONTAL"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "tabs": "1745255441",

&nbsp;           "left-button": "false",

&nbsp;           "more-tabs": "false",

&nbsp;           "truncation": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webfilters-chips": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-chips": "true",

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webbutton": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "items": {

&nbsp;         "children": \[

&nbsp;           "callout-hotel-v3",

&nbsp;           "callout-hotel-v3",

&nbsp;           "callout-hotel-v3"

&nbsp;         ]

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-md (1280-1439), # col=2, display=carousel",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-md (1280-1439)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 1340,

&nbsp;           "maxWidth": 1440

&nbsp;         }

&nbsp;       },

&nbsp;       "wrapper": {

&nbsp;         "styles": {

&nbsp;           "minWidth": 1152,

&nbsp;           "maxWidth": 1312

&nbsp;         }

&nbsp;       },

&nbsp;       "display-options": {

&nbsp;         "children": \[

&nbsp;           "filters",

&nbsp;           "webbutton"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "layoutMode": "HORIZONTAL"

&nbsp;         }

&nbsp;       },

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "tabs": "1745255441",

&nbsp;           "left-button": "false",

&nbsp;           "more-tabs": "false",

&nbsp;           "truncation": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webfilters-chips": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-chips": "true",

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webbutton": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "items": {

&nbsp;         "children": \[

&nbsp;           "callout-hotel-v3",

&nbsp;           "callout-hotel-v3",

&nbsp;           "callout-hotel-v3"

&nbsp;         ]

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[]

}

