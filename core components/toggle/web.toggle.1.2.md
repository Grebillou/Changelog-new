{

&nbsp; "title": "webtoggle",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "toggle": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "base-toggle"

&nbsp;   },

&nbsp;   "label": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "texts": {

&nbsp;     "type": "container",

&nbsp;     "detectedIn": "on=false, size=md, position=start, content=label+desc, :state=default"

&nbsp;   },

&nbsp;   "toggle-label-strong": {

&nbsp;     "type": "text",

&nbsp;     "detectedIn": "on=false, size=md, position=start, content=label+desc, :state=default"

&nbsp;   },

&nbsp;   "description-text": {

&nbsp;     "type": "text",

&nbsp;     "detectedIn": "on=false, size=md, position=start, content=label+desc, :state=default"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "on": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "size": {

&nbsp;     "type": "string",

&nbsp;     "default": "md",

&nbsp;     "enum": \[

&nbsp;       "md",

&nbsp;       "sm"

&nbsp;     ]

&nbsp;   },

&nbsp;   "position": {

&nbsp;     "type": "string",

&nbsp;     "default": "start",

&nbsp;     "enum": \[

&nbsp;       "start",

&nbsp;       "end"

&nbsp;     ]

&nbsp;   },

&nbsp;   "content": {

&nbsp;     "type": "string",

&nbsp;     "default": "label",

&nbsp;     "enum": \[

&nbsp;       "label",

&nbsp;       "label+desc"

&nbsp;     ]

&nbsp;   },

&nbsp;   "state": {

&nbsp;     "type": "string",

&nbsp;     "default": "default",

&nbsp;     "enum": \[

&nbsp;       "default",

&nbsp;       "hover",

&nbsp;       "disabled"

&nbsp;     ]

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": "on=false, size=md, position=start, content=label, :state=default",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "toggle",

&nbsp;         "label"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "counterAxisAlignItems": "CENTER",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/xs"

&nbsp;       }

&nbsp;     },

&nbsp;     "toggle": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/surface-container-low",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "width": 57

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "accessibility": "false",

&nbsp;         "size": "md",

&nbsp;         "state": "default",

&nbsp;         "on": "false"

&nbsp;       }

&nbsp;     },

&nbsp;     "label": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-mid",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "label-regular-01"

&nbsp;       }

&nbsp;     },

&nbsp;     "texts": {

&nbsp;       "children": \[

&nbsp;         "toggle-label-strong",

&nbsp;         "description-text"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       }

&nbsp;     },

&nbsp;     "toggle-label-strong": {

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-mid",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "label-strong-01"

&nbsp;       }

&nbsp;     },

&nbsp;     "description-text": {

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-mid",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "body-regular-01",

&nbsp;         "textAlignVertical": "CENTER"

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": "on=false, size=md, position=start, content=label, :state=hover",

&nbsp;     "configuration": {

&nbsp;       ":state": "hover"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "toggle": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/hover/surface-container-low"

&nbsp;         },

&nbsp;         "propConfigurations": {

&nbsp;           "accessibility": "false",

&nbsp;           "state": "hover"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "on=false, size=md, position=start, content=label, :state=disabled",

&nbsp;     "configuration": {

&nbsp;       ":state": "disabled"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "styles": {

&nbsp;           "opacity": 0.38

&nbsp;         }

&nbsp;       },

&nbsp;       "toggle": {

&nbsp;         "propConfigurations": {

&nbsp;           "accessibility": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "on=false, size=md, position=start, content=label+desc, :state=default",

&nbsp;     "configuration": {

&nbsp;       "content": "label+desc"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "toggle",

&nbsp;           "texts"

&nbsp;         ],

&nbsp;         "styles": {

&nbsp;           "counterAxisAlignItems": "MIN"

&nbsp;         }

&nbsp;       },

&nbsp;       "toggle": {

&nbsp;         "propConfigurations": {

&nbsp;           "accessibility": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "texts": {

&nbsp;         "parent": "root"

&nbsp;       },

&nbsp;       "toggle-label-strong": {

&nbsp;         "parent": "texts"

&nbsp;       },

&nbsp;       "description-text": {

&nbsp;         "parent": "texts"

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "on=false, size=md, position=end, content=label, :state=default",

&nbsp;     "configuration": {

&nbsp;       "position": "end"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "label",

&nbsp;           "toggle"

&nbsp;         ]

&nbsp;       },

&nbsp;       "toggle": {

&nbsp;         "propConfigurations": {

&nbsp;           "accessibility": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "on=false, size=sm, position=start, content=label, :state=default",

&nbsp;     "configuration": {

&nbsp;       "size": "sm"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "toggle": {

&nbsp;         "propConfigurations": {

&nbsp;           "accessibility": "false",

&nbsp;           "size": "sm"

&nbsp;         }

&nbsp;       },

&nbsp;       "label": {

&nbsp;         "styles": {

&nbsp;           "textStyleId": "label-regular-02"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": "on=true, size=md, position=start, content=label, :state=default",

&nbsp;     "configuration": {

&nbsp;       "on": true

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "toggle": {

&nbsp;         "styles": {

&nbsp;           "fills": "colorModes/wel/sem/color/accent"

&nbsp;         },

&nbsp;         "propConfigurations": {

&nbsp;           "accessibility": "false",

&nbsp;           "on": "true"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[]

}

