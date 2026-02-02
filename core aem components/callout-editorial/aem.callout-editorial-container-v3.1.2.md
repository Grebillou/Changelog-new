{

&nbsp; "title": "aemcallout-editorial-container-v3",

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

&nbsp;   "tabs-chips": {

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

&nbsp;   "carousel": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "content-section": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "callout-editorial-v3": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "callout-editorial-v3"

&nbsp;   },

&nbsp;   "webpagination-condensed": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webpagination-condensed"

&nbsp;   },

&nbsp;   "grid": {

&nbsp;     "type": "container",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), display=grid, layout=1-section, # col=2"

&nbsp;   },

&nbsp;   "line-1": {

&nbsp;     "type": "container",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), display=grid, layout=1-section, # col=2"

&nbsp;   },

&nbsp;   "line-2": {

&nbsp;     "type": "container",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), display=grid, layout=1-section, # col=2"

&nbsp;   },

&nbsp;   "webpagination-default": {

&nbsp;     "type": "instance",

&nbsp;     "detectedIn": "breakpoint=mobile (320-767), display=grid, layout=1-section, # col=2",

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

&nbsp;   "display": {

&nbsp;     "type": "string",

&nbsp;     "default": "carousel",

&nbsp;     "enum": \[

&nbsp;       "carousel",

&nbsp;       "grid"

&nbsp;     ]

&nbsp;   },

&nbsp;   "layout": {

&nbsp;     "type": "string",

&nbsp;     "default": "1-section",

&nbsp;     "enum": \[

&nbsp;       "1-section",

&nbsp;       "hero-left",

&nbsp;       "hero-right"

&nbsp;     ]

&nbsp;   },

&nbsp;   "": {

&nbsp;     "type": "string",

&nbsp;     "default": "2",

&nbsp;     "enum": \[

&nbsp;       "2",

&nbsp;       "3",

&nbsp;       "4",

&nbsp;       "5"

&nbsp;     ]

&nbsp;   },

&nbsp;   "side-callout-4": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "side-callout-3": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "side-callout-2": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "filters-chips": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "tabs": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "line-2": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "line-3": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "breakpoint=mobile (320-767), display=carousel, layout=1-section, # col=2",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "wrapper"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "width": 375,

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

&nbsp;         "carousel"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "minWidth": 288,

&nbsp;         "maxWidth": 735,

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/lg"

&nbsp;       }

&nbsp;     },

&nbsp;     "display-options": {

&nbsp;       "parent": "wrapper",

&nbsp;       "children": \[

&nbsp;         "tabs-chips"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/lg"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/display-options"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "tabs-chips": {

&nbsp;       "parent": "display-options",

&nbsp;       "children": \[

&nbsp;         "webtabs",

&nbsp;         "webfilters-chips"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": 24

&nbsp;       }

&nbsp;     },

&nbsp;     "webtabs": {

&nbsp;       "parent": "tabs-chips",

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 343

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

&nbsp;       "parent": "tabs-chips",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "left": "false",

&nbsp;         "right": "true",

&nbsp;         "more-chips": "true",

&nbsp;         "truncation": "true",

&nbsp;         "chips": "1593432",

&nbsp;         "align": "flex-start"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/-> filters-chips"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "carousel": {

&nbsp;       "parent": "wrapper",

&nbsp;       "children": \[

&nbsp;         "content-section",

&nbsp;         "webpagination-condensed"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/lg"

&nbsp;       }

&nbsp;     },

&nbsp;     "content-section": {

&nbsp;       "parent": "carousel",

&nbsp;       "children": \[

&nbsp;         "callout-editorial-v3",

&nbsp;         "callout-editorial-v3"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "width": 638,

&nbsp;         "primaryAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/sizing/grid/gutter"

&nbsp;       }

&nbsp;     },

&nbsp;     "callout-editorial-v3": {

&nbsp;       "parent": "content-section",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "key-information": "true",

&nbsp;         "cta": "true",

&nbsp;         "description": "true",

&nbsp;         "kicker": "kicker",

&nbsp;         "badge-3": "true",

&nbsp;         "badge-2": "true",

&nbsp;         "badges": "true",

&nbsp;         "usp": "true",

&nbsp;         "logo": "false",

&nbsp;         "background": "no"

&nbsp;       }

&nbsp;     },

&nbsp;     "webpagination-condensed": {

&nbsp;       "parent": "carousel",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "counter": "true",

&nbsp;         "step": "1-4",

&nbsp;         "size": "sm",

&nbsp;         "align": "right",

&nbsp;         "loop": "false"

&nbsp;       }

&nbsp;     },

&nbsp;     "grid": {

&nbsp;       "styles": {

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/lg"

&nbsp;       }

&nbsp;     },

&nbsp;     "line-1": {

&nbsp;       "children": \[

&nbsp;         "callout-editorial-v3",

&nbsp;         "callout-editorial-v3"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/lg"

&nbsp;       }

&nbsp;     },

&nbsp;     "line-2": {

&nbsp;       "children": \[

&nbsp;         "callout-editorial-v3",

&nbsp;         "callout-editorial-v3"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/lg"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/line 2"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "webpagination-default": {

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "breakpoint": "tablet-768-1023"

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

&nbsp;     "name": "breakpoint=mobile (320-767), display=carousel, layout=1-section, # col=3",

&nbsp;     "configuration": {

&nbsp;       "# col": "3"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-tabs": "false",

&nbsp;           "left-button": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webfilters-chips": {

&nbsp;         "propConfigurations": {

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "callout-editorial-v3": {

&nbsp;         "propConfigurations": {

&nbsp;           "logo": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), display=carousel, layout=1-section, # col=4",

&nbsp;     "configuration": {

&nbsp;       "# col": "4"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-tabs": "false",

&nbsp;           "left-button": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webfilters-chips": {

&nbsp;         "propConfigurations": {

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "callout-editorial-v3": {

&nbsp;         "propConfigurations": {

&nbsp;           "logo": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), display=carousel, layout=1-section, # col=5",

&nbsp;     "configuration": {

&nbsp;       "# col": "5"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "webtabs": {

&nbsp;         "propConfigurations": {

&nbsp;           "more-tabs": "false",

&nbsp;           "left-button": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webfilters-chips": {

&nbsp;         "propConfigurations": {

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "callout-editorial-v3": {

&nbsp;         "propConfigurations": {

&nbsp;           "logo": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), display=grid, layout=1-section, # col=2",

&nbsp;     "configuration": {

&nbsp;       "display": "grid"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "counterAxisAlignItems": "CENTER",

&nbsp;           "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/md"

&nbsp;         }

&nbsp;       },

&nbsp;       "wrapper": {

&nbsp;         "children": \[

&nbsp;           "display-options",

&nbsp;           "grid"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "counterAxisAlignItems": "CENTER"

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

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "grid": {

&nbsp;         "parent": "wrapper"

&nbsp;       },

&nbsp;       "line-1": {

&nbsp;         "parent": "grid"

&nbsp;       },

&nbsp;       "callout-editorial-v3": {

&nbsp;         "parent": "line-2",

&nbsp;         "propConfigurations": {

&nbsp;           "logo": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "line-2": {

&nbsp;         "parent": "grid"

&nbsp;       },

&nbsp;       "webpagination-default": {

&nbsp;         "parent": "grid"

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=tablet (768-1023), display=carousel, layout=1-section, # col=2",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "tablet (768-1023)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 768

&nbsp;         }

&nbsp;       },

&nbsp;       "wrapper": {

&nbsp;         "styles": {

&nbsp;           "minWidth": 704,

&nbsp;           "maxWidth": 959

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

&nbsp;           "truncation": "true",

&nbsp;           "more-chips": "true",

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "content-section": {

&nbsp;         "children": \[

&nbsp;           "callout-editorial-v3",

&nbsp;           "callout-editorial-v3",

&nbsp;           "callout-editorial-v3"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "width": 978,

&nbsp;           "primaryAxisAlignItems": "MIN"

&nbsp;         }

&nbsp;       },

&nbsp;       "callout-editorial-v3": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FIXED",

&nbsp;           "width": 340

&nbsp;         },

&nbsp;         "propConfigurations": {

&nbsp;           "logo": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webpagination-condensed": {

&nbsp;         "propConfigurations": {

&nbsp;           "size": "md"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-sm (1024-1279), display=carousel, layout=1-section, # col=2",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-sm (1024-1279)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 1024,

&nbsp;           "itemSpacing": 0

&nbsp;         }

&nbsp;       },

&nbsp;       "wrapper": {

&nbsp;         "styles": {

&nbsp;           "minWidth": 960,

&nbsp;           "maxWidth": 1215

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

&nbsp;           "truncation": "true",

&nbsp;           "more-chips": "true",

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "content-section": {

&nbsp;         "children": \[

&nbsp;           "callout-editorial-v3",

&nbsp;           "callout-editorial-v3",

&nbsp;           "callout-editorial-v3"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "HUG"

&nbsp;         }

&nbsp;       },

&nbsp;       "callout-editorial-v3": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FIXED",

&nbsp;           "width": 468

&nbsp;         },

&nbsp;         "propConfigurations": {

&nbsp;           "logo": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webpagination-condensed": {

&nbsp;         "propConfigurations": {

&nbsp;           "size": "md"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-md (1280-1439), display=carousel, layout=1-section, # col=2",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-md (1280-1439)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 1312,

&nbsp;           "minWidth": 1152,

&nbsp;           "maxWidth": 1312,

&nbsp;           "itemSpacing": 0

&nbsp;         }

&nbsp;       },

&nbsp;       "wrapper": {

&nbsp;         "styles": {

&nbsp;           "minWidth": null,

&nbsp;           "maxWidth": null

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

&nbsp;           "truncation": "true",

&nbsp;           "more-chips": "true",

&nbsp;           "left": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "content-section": {

&nbsp;         "children": \[

&nbsp;           "callout-editorial-v3",

&nbsp;           "callout-editorial-v3",

&nbsp;           "callout-editorial-v3"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "width": 1830

&nbsp;         }

&nbsp;       },

&nbsp;       "callout-editorial-v3": {

&nbsp;         "propConfigurations": {

&nbsp;           "logo": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "webpagination-condensed": {

&nbsp;         "propConfigurations": {

&nbsp;           "size": "md"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[

&nbsp;   {

&nbsp;     "layout": "hero-left"

&nbsp;   },

&nbsp;   {

&nbsp;     "layout": "hero-right"

&nbsp;   }

&nbsp; ]

}

