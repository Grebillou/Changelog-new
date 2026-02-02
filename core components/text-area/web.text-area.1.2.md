{

&nbsp; "title": "webtext-area",

&nbsp; "anatomy": {

&nbsp;   "root": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "labelassistive": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "labeloption": {

&nbsp;     "type": "container"

&nbsp;   },

&nbsp;   "label": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "optional": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "assistive-text": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "baseinput": {

&nbsp;     "type": "instance",

&nbsp;     "instanceOf": "baseinput"

&nbsp;   },

&nbsp;   "character-limit": {

&nbsp;     "type": "text"

&nbsp;   },

&nbsp;   "caption": {

&nbsp;     "type": "container",

&nbsp;     "detectedIn": ":state=error"

&nbsp;   },

&nbsp;   "message": {

&nbsp;     "type": "text",

&nbsp;     "detectedIn": ":state=error"

&nbsp;   }

&nbsp; },

&nbsp; "props": {

&nbsp;   "label": {

&nbsp;     "type": "string",

&nbsp;     "default": "Label"

&nbsp;   },

&nbsp;   "optional": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "character-limit": {

&nbsp;     "type": "boolean",

&nbsp;     "default": true

&nbsp;   },

&nbsp;   "assistive-text": {

&nbsp;     "type": "boolean",

&nbsp;     "default": false

&nbsp;   },

&nbsp;   "assist-txt": {

&nbsp;     "type": "string",

&nbsp;     "default": "Assistive text"

&nbsp;   },

&nbsp;   "error-message": {

&nbsp;     "type": "string",

&nbsp;     "default": "Message"

&nbsp;   },

&nbsp;   "state": {

&nbsp;     "type": "string",

&nbsp;     "default": "default",

&nbsp;     "enum": \[

&nbsp;       "disabled",

&nbsp;       "default",

&nbsp;       "typing",

&nbsp;       "filled",

&nbsp;       "error",

&nbsp;       "success"

&nbsp;     ]

&nbsp;   }

&nbsp; },

&nbsp; "default": {

&nbsp;   "name": ":state=default",

&nbsp;   "elements": {

&nbsp;     "root": {

&nbsp;       "children": \[

&nbsp;         "labelassistive",

&nbsp;         "baseinput",

&nbsp;         "character-limit"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "height": 232,

&nbsp;         "counterAxisAlignItems": "MAX",

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/stack/xs"

&nbsp;       }

&nbsp;     },

&nbsp;     "labelassistive": {

&nbsp;       "parent": "root",

&nbsp;       "children": \[

&nbsp;         "labeloption",

&nbsp;         "assistive-text"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "VERTICAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG"

&nbsp;       }

&nbsp;     },

&nbsp;     "labeloption": {

&nbsp;       "parent": "labelassistive",

&nbsp;       "children": \[

&nbsp;         "label",

&nbsp;         "optional"

&nbsp;       ],

&nbsp;       "styles": {

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": 4

&nbsp;       }

&nbsp;     },

&nbsp;     "label": {

&nbsp;       "parent": "labeloption",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-mid",

&nbsp;         "layoutSizingHorizontal": "HUG",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "label-regular-01"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/label"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "optional": {

&nbsp;       "parent": "labeloption",

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-low",

&nbsp;         "textStyleId": "body-regular-01",

&nbsp;         "width": 300,

&nbsp;         "height": 24

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/optional"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "assistive-text": {

&nbsp;       "parent": "labelassistive",

&nbsp;       "styles": {

&nbsp;         "visible": false,

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-low",

&nbsp;         "textStyleId": "body-regular-02",

&nbsp;         "width": 343,

&nbsp;         "height": 20

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/assistive-text"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "baseinput": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/surface-container-low",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "FILL"

&nbsp;       },

&nbsp;       "propConfigurations": {

&nbsp;         "left-icon": "161764143289",

&nbsp;         "value": "placeholder-text",

&nbsp;         "icon-action": "161764143106",

&nbsp;         "size": "md"

&nbsp;       }

&nbsp;     },

&nbsp;     "character-limit": {

&nbsp;       "parent": "root",

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/on-surface-low",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "body-regular-02",

&nbsp;         "textAlignHorizontal": "RIGHT",

&nbsp;         "width": 162

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "visible": {

&nbsp;           "$ref": "#/props/character-limit"

&nbsp;         }

&nbsp;       }

&nbsp;     },

&nbsp;     "caption": {

&nbsp;       "styles": {

&nbsp;         "primaryAxisAlignItems": "MAX",

&nbsp;         "counterAxisAlignItems": "BASELINE",

&nbsp;         "layoutMode": "HORIZONTAL",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "itemSpacing": "breakpoints/wel/sem/spacingStatic/inline/sm"

&nbsp;       }

&nbsp;     },

&nbsp;     "message": {

&nbsp;       "styles": {

&nbsp;         "fills": "colorModes/wel/sem/color/danger",

&nbsp;         "layoutSizingHorizontal": "FILL",

&nbsp;         "layoutSizingVertical": "HUG",

&nbsp;         "textStyleId": "caption-regular"

&nbsp;       },

&nbsp;       "propReferences": {

&nbsp;         "characters": {

&nbsp;           "$ref": "#/props/error message"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; },

&nbsp; "variants": \[

&nbsp;   {

&nbsp;     "name": ":state=disabled",

&nbsp;     "configuration": {

&nbsp;       ":state": "disabled"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "label": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "assistive-text": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "baseinput": {

&nbsp;         "styles": {

&nbsp;           "opacity": 0.38

&nbsp;         },

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "true",

&nbsp;           "icon-action": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": ":state=typing",

&nbsp;     "configuration": {

&nbsp;       ":state": "typing"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "label": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "assistive-text": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "baseinput": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "true",

&nbsp;           "value": "the-us",

&nbsp;           "icon-action": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": ":state=filled",

&nbsp;     "configuration": {

&nbsp;       ":state": "filled"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "label": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "assistive-text": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "baseinput": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "true",

&nbsp;           "value": "the-user-has-typed-content-on-several-lines-that-triggers-an-error-an-error-icon-shows-middle-aligned-as-well-as-an-error-message-to-give-more-context-as-to-what-has-caused-the-error-the-size-of-the-container-doesnt-change",

&nbsp;           "icon-action": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": ":state=error",

&nbsp;     "configuration": {

&nbsp;       ":state": "error"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "root": {

&nbsp;         "children": \[

&nbsp;           "labelassistive",

&nbsp;           "baseinput",

&nbsp;           "caption"

&nbsp;         ]

&nbsp;       },

&nbsp;       "label": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "assistive-text": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "baseinput": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "true",

&nbsp;           "value": "the-user-has-typed-content-on-several-lines-that-triggers-an-error-an-error-icon-shows-middle-aligned-as-well-as-an-error-message-to-give-more-context-as-to-what-has-caused-the-error-the-size-of-the-container-doesnt-change",

&nbsp;           "icon-action": "false"

&nbsp;         }

&nbsp;       },

&nbsp;       "caption": {

&nbsp;         "parent": "root"

&nbsp;       },

&nbsp;       "message": {

&nbsp;         "parent": "caption"

&nbsp;       },

&nbsp;       "character-limit": {

&nbsp;         "parent": "caption",

&nbsp;         "propReferences": {

&nbsp;           "visible": null

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   },

&nbsp;   {

&nbsp;     "name": ":state=success",

&nbsp;     "configuration": {

&nbsp;       ":state": "success"

&nbsp;     },

&nbsp;     "elements": {

&nbsp;       "label": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "assistive-text": {

&nbsp;         "propReferences": {

&nbsp;           "characters": null

&nbsp;         }

&nbsp;       },

&nbsp;       "baseinput": {

&nbsp;         "propConfigurations": {

&nbsp;           "left-icon": "true",

&nbsp;           "value": "the-user-has-typed-content-on-several-lines-that-triggers-an-error-an-error-icon-shows-middle-aligned-as-well-as-an-error-message-to-give-more-context-as-to-what-has-caused-the-error-the-size-of-the-container-doesnt-change",

&nbsp;           "icon-action": "false"

&nbsp;         }

&nbsp;       }

&nbsp;     }

&nbsp;   }

&nbsp; ],

&nbsp; "invalidConfigurations": \[]

}

