# Options
Descriptions of the Note Taker options.

## Theme
The theme to use (Light or Dark). This corresponds to the colors in the options below.  
Default: `Light`

## Background & Font Colors (Light)
The colors to use in the popup when the [theme](#theme) option is set to light.  
Background Color Default: `FFFFFF`  
Font Color Default: `000000`

## Background & Font Color (Dark)
The colors to use in the popup when the [theme](#theme) option is set to dark.  
Background Color Default: `000000`  
Font Color Default: `FFFFFF`

## Text Box Width
The width of the text box in pixels.  
Default: `400`

## Text Box Height
The height of the text box in pixels.  
Default: `300`

## Font
The font to use in the text box. Uses the fonts set in `about:preferences`.  
Setting this to custom will enable the Font CSS option.  
Default: `Default`

## Custom Font CSS
The font to use in the text box [written as CSS](https://developer.mozilla.org/en-US/docs/Web/CSS/font-family).  
Example Usage: Set to `"Comic Sans MS"` to use Comic Sans as the font in the text box.  

## Font Size
The size of the font in the text box in pixels.  
Default: `16`

## Default Display
The display to show when opening the popup (Site Notes or General Notes).  
Site Notes makes a new note for every site (domain).  
Default: `General Notes`

## Site Mode
Whether to use per-domain or per-URL site notes.  
Example:
 * When set to URL, `developer.mozilla.org/en-US/Add-ons/WebExtensions` and `developer.mozilla.org/en-US/docs/Web/HTML` return different notes.  
 * When set to domain, `developer.mozilla.org/en-US/Add-ons/WebExtensions` and `developer.mozilla.org/en-US/docs/Web/HTML` return the same notes (`mozilla.org`).

Default: `Domain`

## Site Notes in Private Browsing
Whether to allow site notes in private windows. Falls back to general notes if set to disable.  
Default: `Disable`

## Subdomains Mode
Whether to ignore (whitelist) or enforce (blacklist) subdomains. Does nothing if [Site Mode](#site-mode) is set to URL.  
Setting this to whitelist will make Site Notes ignore subdomains unless the domain is listed in the [Ignore/Enforce Subdomains](#ignore-enforce-subdomains) option.  
The opposite is true for blacklist.  
Example: 
 * When set to whitelist, `addons.mozilla.org` and `developer.mozilla.org` will return the same notes (`mozilla.org`).  
 * When set to blacklist, `addons.mozilla.org` and `developer.mozilla.org` will return different notes.
Default: `Blacklist`

## Ignore/Enforce Subdomains
A list of domains (separated by spaces) to whitelist or blacklist subdomains on. Blacklisting or Whitelisting depends on the [Subdomains Mode](#subdomains-mode) option.  
Example:  
 * When set to whitelist and `mozilla.org` is in the list, `addons.mozilla.org` and `developer.mozilla.org` will return different notes.
