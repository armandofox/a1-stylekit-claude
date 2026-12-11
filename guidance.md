# Guidance for editing the Audience1st stylesheet

(Starter text: replace this whole file with your own guidance. It is sent to Claude with every request.)

## Phrases people use and the elements they mean
- "the banner" / "the header" / "the logo area" -> `#header` (the organization's logo and name are usually added here with `background-image`, or with `content` on `#top_level_banner_text::before`)
- "the page background" -> `#outer_wrapper`
- "the main white area" / "the content area" -> `#inner_wrapper`
- "the text font" -> `.themed`

## Where to focus
- `#outer_wrapper` and `#inner_wrapper` control the overall layout.
- `#header` is made full-width with a viewport-width trick; keep that unless asked to change it.

## Do not change
- Nothing is protected yet.

## Notes
- `#inner_wrapper` has `min-width: 960px`, so the page scrolls sideways on narrow screens unless that is changed.

- If the user specifies an image URL to incorporate into the CSS, make sure that the image is publicly downloadable at an 'https' origin URL with no authentication.  If the user specifies 'http', warn them that it must be 'https' rather than silently correcting it.  If the image cannot be downloaded at the given URL, give the English-language description of the HTTP error code and any accompanying error text.
