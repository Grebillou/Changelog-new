{

&nbsp; "title": "webslideshow",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "webmedia-fixed": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webmedia-fixed"

&nbsp;   },

&nbsp;   "gallery": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webbadge-counter"

&nbsp;   },

&nbsp;   "controllers": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "webbutton-icon": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "webbutton-icon"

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

&nbsp;   "fullscreen": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "open-gallery": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "breakpoint=mobile (320-767), fullscreen=false",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "webmedia-fixed",

&nbsp;         "gallery",

&nbsp;         "controllers"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "cornerRadius": "radius/wel/sem/borderRadius/sm",

&nbsp;         "width": 343,

&nbsp;         "primaryAxisAlignItems": "CENTER",

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL"

&nbsp;       }

&nbsp;     },

&nbsp;     "webmedia-fixed": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/inverse",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "placeholder": "true",

&nbsp;         "controllers": "false",

&nbsp;         "overlay": "false",

&nbsp;         "caption": "false",

&nbsp;         "type": "image"

&nbsp;       }

&nbsp;     },

&nbsp;     "gallery": {

&nbsp;       "parent": "gallery",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/overlay-hi",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "gallery": "true",

&nbsp;         "text": "see-all-photos-38"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/open gallery"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "controllers": {

&nbsp;       "parent": "root",

&nbsp;       "children": \[

&nbsp;         "webbutton-icon",

&nbsp;         "webbutton-icon"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "locked": true,

&nbsp;         "width": 343,

&nbsp;         "height": 429,

&nbsp;         "primaryAxisAlignItems": "SPACE\_BETWEEN",

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutPositioning": "ABSOLUTE",

&nbsp;         "itemSpacing": 1084,

&nbsp;         "paddingLeft": "breakpoints/wel/sem/spacingDynamic/inset/xl",

&nbsp;         "paddingRight": "breakpoints/wel/sem/spacingDynamic/inset/xl",

&nbsp;         "paddingTop": "breakpoints/wel/sem/spacingDynamic/inset/xl",

&nbsp;         "paddingBottom": "breakpoints/wel/sem/spacingDynamic/inset/xl"

&nbsp;       }

&nbsp;     },

&nbsp;     "webbutton-icon": {

&nbsp;       "parent": "controllers",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/primary",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "icon": "161764143166",

&nbsp;         "size": "xs",

&nbsp;         "function": "secondary",

&nbsp;         "state": "default"

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "breakpoint=mobile (320-767), fullscreen=true",

&nbsp;     "configuration": {

&nbsp;       "fullscreen": true

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "cornerRadius": 0,

&nbsp;           "width": 375

&nbsp;         }

&nbsp;       },

&nbsp;       "webmedia-fixed": {

&nbsp;         "propConfigurations": {

&nbsp;           "controllers": "false",

&nbsp;           "overlay": "false",

&nbsp;           "caption": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "controllers": {

&nbsp;         "styles": {

&nbsp;           "width": 374,

&nbsp;           "height": 469,

&nbsp;           "paddingLeft": "breakpoints/wel/sem/sizing/grid/margins",

&nbsp;           "paddingRight": "breakpoints/wel/sem/sizing/grid/margins",

&nbsp;           "paddingTop": "breakpoints/wel/sem/spacingDynamic/pinchVertical/xl",

&nbsp;           "paddingBottom": "breakpoints/wel/sem/spacingDynamic/pinchVertical/xl"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=tablet (768-1023), fullscreen=false",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "tablet (768-1023)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 704

&nbsp;         }

&nbsp;       },

&nbsp;       "webmedia-fixed": {

&nbsp;         "propConfigurations": {

&nbsp;           "controllers": "false",

&nbsp;           "overlay": "false",

&nbsp;           "caption": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "controllers": {

&nbsp;         "styles": {

&nbsp;           "width": 704,

&nbsp;           "height": 469

&nbsp;         }

&nbsp;       },

&nbsp;       "webbutton-icon": {

&nbsp;         "propConfigurations": {

&nbsp;           "size": "sm"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-sm (1024-1279), fullscreen=false",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-sm (1024-1279)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 992

&nbsp;         }

&nbsp;       },

&nbsp;       "webmedia-fixed": {

&nbsp;         "propConfigurations": {

&nbsp;           "controllers": "false",

&nbsp;           "overlay": "false",

&nbsp;           "caption": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "controllers": {

&nbsp;         "styles": {

&nbsp;           "width": 992,

&nbsp;           "height": 451

&nbsp;         }

&nbsp;       },

&nbsp;       "webbutton-icon": {

&nbsp;         "propConfigurations": {

&nbsp;           "size": "sm"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "breakpoint=desktop-md (1280-1439), fullscreen=false",

&nbsp;     "configuration": {

&nbsp;       "breakpoint": "desktop-md (1280-1439)"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "width": 1212

&nbsp;         }

&nbsp;       },

&nbsp;       "webmedia-fixed": {

&nbsp;         "propConfigurations": {

&nbsp;           "controllers": "false",

&nbsp;           "overlay": "false",

&nbsp;           "caption": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "controllers": {

&nbsp;         "styles": {

&nbsp;           "width": 1212,

&nbsp;           "height": 551

&nbsp;         }

&nbsp;       },

&nbsp;       "webbutton-icon": {

&nbsp;         "propConfigurations": {

&nbsp;           "size": "sm"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[]

}

