{

&nbsp; "title": "aemcallout-marketing-container",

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

&nbsp;   "item-3": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "callout-marketing"

&nbsp;   },

&nbsp;   "item-1": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "callout-marketing"

&nbsp;   },

&nbsp;   "item-2": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "callout-marketing"

&nbsp;   },

&nbsp;   "webpagination-condensed": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webpagination-condensed"

&nbsp;   },

&nbsp;   "item-4": {

&nbsp;     "type": "instance",

&nbsp;     "detectedIn": "breakpoint=tablet (768-1023), # columns=2, carousel=True",

&nbsp;     "instanceOf": "callout-marketing"

&nbsp;   },

&nbsp;   "callout-marketing": {

&nbsp;     "type": "instance",

&nbsp;     "detectedIn": "breakpoint=desktop-sm (1024-1279), # columns=2, carousel=True",

&nbsp;     "instanceOf": "callout-marketing"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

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

&nbsp;   "carousel": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "breakpoint=mobile (320-767), # columns=2, carousel=True",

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

&nbsp;         "item-3",

&nbsp;         "item-1",

&nbsp;         "item-2"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "width": 343,

&nbsp;         "primaryAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingDynamic/inline/xl"

&nbsp;       }

&nbsp;     },

&nbsp;     "item-3": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "opacity": 0,

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 311

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "kicker": "true",

&nbsp;         "description": "true",

&nbsp;         "background-enabled": "no"

&nbsp;       }

&nbsp;     },

&nbsp;     "item-1": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 311

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "kicker": "true",

&nbsp;         "description": "true",

&nbsp;         "background-enabled": "no"

&nbsp;       }

&nbsp;     },

&nbsp;     "item-2": {

&nbsp;       "parent": "items",

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 311

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "kicker": "true",

&nbsp;         "description": "true",

&nbsp;         "background-enabled": "no"

&nbsp;       }

&nbsp;     },

&nbsp;     "webpagination-condensed": {

&nbsp;       "parent": "webcarousel",

&nbsp;       "styles": {

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "step": "1-3",

&nbsp;         "counter": "true",

&nbsp;         "size": "sm",

&nbsp;         "align": "right",

&nbsp;         "loop": "false"

&nbsp;       }

&nbsp;     },

&nbsp;     "item-4": {

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 340

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "kicker": "true",

&nbsp;         "description": "true",

&nbsp;         "background-enabled": "no"

&nbsp;       }

&nbsp;     },

&nbsp;     "callout-marketing": {

&nbsp;       "styles": {

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 468

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "kicker": "true",

&nbsp;         "description": "true",

&nbsp;         "background-enabled": "no"

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), # columns=3, carousel=True",

&nbsp;     "configuration": {

&nbsp;       "# columns": "3"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "item-3": {

&nbsp;         "styles": {

&nbsp;           "opacity": 1

&nbsp;         }

&nbsp;       },

&nbsp;       "webpagination-condensed": {

&nbsp;         "propConfigurations": {

&nbsp;           "step": "1-4"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), # columns=4, carousel=True",

&nbsp;     "configuration": {

&nbsp;       "# columns": "4"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "item-3": {

&nbsp;         "styles": {

&nbsp;           "opacity": 1

&nbsp;         }

&nbsp;       },

&nbsp;       "webpagination-condensed": {

&nbsp;         "propConfigurations": {

&nbsp;           "step": "1-5"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=tablet (768-1023), # columns=2, carousel=True",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "tablet (768-1023)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 768

&nbsp;         }

&nbsp;       },

&nbsp;       "webcarousel": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FIXED",

&nbsp;           "width": "breakpoints/wel/sem/sizing/grid/fullGrid"

&nbsp;         }

&nbsp;       },

&nbsp;       "items": {

&nbsp;         "children": \[

&nbsp;           "item-4",

&nbsp;           "item-1",

&nbsp;           "item-2",

&nbsp;           "item-3"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FILL"

&nbsp;         }

&nbsp;       },

&nbsp;       "item-4": {

&nbsp;         "parent": "items"

&nbsp;       },

&nbsp;       "item-3": {

&nbsp;         "styles": {

&nbsp;           "opacity": 1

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

&nbsp;     "name": "breakpoint=desktop-sm (1024-1279), # columns=2, carousel=True",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-sm (1024-1279)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 1024

&nbsp;         }

&nbsp;       },

&nbsp;       "webcarousel": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FIXED",

&nbsp;           "width": "breakpoints/wel/sem/sizing/grid/fullGrid"

&nbsp;         }

&nbsp;       },

&nbsp;       "items": {

&nbsp;         "children": \[

&nbsp;           "callout-marketing",

&nbsp;           "callout-marketing",

&nbsp;           "callout-marketing",

&nbsp;           "callout-marketing"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FILL"

&nbsp;         }

&nbsp;       },

&nbsp;       "callout-marketing": {

&nbsp;         "parent": "items"

&nbsp;       },

&nbsp;       "webpagination-condensed": {

&nbsp;         "propConfigurations": {

&nbsp;           "size": "md"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-md (1280-1439), # columns=2, carousel=True",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-md (1280-1439)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 1340

&nbsp;         }

&nbsp;       },

&nbsp;       "webcarousel": {

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FIXED",

&nbsp;           "width": "breakpoints/wel/sem/sizing/grid/fullGrid"

&nbsp;         }

&nbsp;       },

&nbsp;       "items": {

&nbsp;         "children": \[

&nbsp;           "callout-marketing",

&nbsp;           "callout-marketing",

&nbsp;           "callout-marketing",

&nbsp;           "callout-marketing"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "layoutSizingHorizontal": "FILL"

&nbsp;         }

&nbsp;       },

&nbsp;       "callout-marketing": {

&nbsp;         "parent": "items"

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

&nbsp;     "carousel": false

&nbsp;   }

&nbsp; ]

}

