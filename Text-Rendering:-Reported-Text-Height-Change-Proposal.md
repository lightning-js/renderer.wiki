## Phase 1: Make Reported Text Height dimension of text based purely on Line Height and number of lines rendered (plus offsetY)
- This is how browsers reports text dimensions for inline-block HTML div tags containing only text.
- Prior to this phase, Reported Text Height was based on:
	- SDF: The actual Y axis extents of the rendered characters.
		- The problem with this is that the presence/absence of descenders (parts of glyphs that hang below the baseline such as in: jqpg) on the last line of text will affect the Reported Text Height. This is generally NOT desired when the Reported Text Height is used for vertically centering text or determining the Y position of the next node in a vertical layout.
	- Canvas (Currently):  Line Height times number of lines
		- **Check if offsetY needs be added, otherwise no change needed
	- Canvas (Renderer PR 158): This behavior, copied from Lightning 2, uses the following formula to calculate the Reported Text Height
		- This formula is mostly based on lineHeight+numLines+offsetY, except for the last line it attempts to ensure the text will fit by adding additional, somewhat arbitrarily defined, pixels.
		```ts
		const baselineOffset = textBaseline !== 'bottom' ? 0.5 * fontSize : 0;
		return (
		  lineHeight * (numLines - 1) +
		  baselineOffset +
		  Math.max(lineHeight, fontSize) +
		  (offsetY || 0)
		);
		```
- If the Line Height is too small there's a chance for characters to bleed out of the reported text dimensions.
	- For Phase 1 the Default Line Height will remain the same as the Font Size. This is NOT always enough to guarantee rendered text will fit within the Reported Text Height. Phase 2 ensures that a Minimum Encapsulating Line Height is the Default Line Height.
## Phase 2: Make the Default Line Height the Minimum Encapsulating Line Height.
- Reasoning:
	- This change will ensure that users who do not explicitly set a Line Height are by default using a value that is enough to make sure the Reported Text Height encapsulates all characters appropriately.
- The Minimum Encapsulating Line Height needed to ensure all characters fit is defined by:
	- SDF: Maximum Character Height for the font based on SDF Font Data
		- This can be calculated by iterating through each character of the font and finding the maximum value of chars[n].yoffset + chars[n].height (SDF Font Data) taken in vertex units and scaled appropriately to screen units.
		- The common.lineHeight property from the SDF Font Data was investigated but this value is not close to being enough for this purpose for reasons that would need deep investigation.
	- Canvas (Preferred): measureText's reported font bounding box height
		- This is equivalent to metrics.fontBoundingBoxAscent + metrics.fontBoundingBoxDescent
		- See also:
			- https://stackoverflow.com/a/45789011
			- https://developer.mozilla.org/en-US/docs/Web/API/TextMetrics/fontBoundingBoxAscent
	- Canvas (Fallback): Use original behavior (font size)
- To do this properly, we will need to default the Line Height property of a Text Node to null (or undefined) and have that indicate to the CoreTextNode that the Line Height shall be set to the Minimum Encapsulating Line Height.
	- As ThreadX does not currently support null (or undefined) values natively for any type, this will require a change in ThreadX to support it.
- Prior to this phase, the Default Line Height for all Text Nodes was the Font Size (which is often less than the Minimum Encapsulating Line Height)
- 
## Phase 3?: Make the Default Vertical Align text property value "middle"
- Reasoning:
	- To better match with how HTML/CSS handles line-by-line vertical alignment of text.
	- The functionality of the Vertical Align text property in Lightning 2/3 is NOT available for HTML/CSS text. The CSS vertical-align property has an entirely different functionality and there is really no equivalent property in CSS that does what Lightning's Vertical Align text property does. In HTML/CSS, text is rendered in the way it would be if the Lightning Vertical Align property was set to "middle".
- The Vertical Align text property defines where text should be aligned vertically for each line within the defined Line Height.
- Prior to this phase, the Default Vertical Align value was "top".