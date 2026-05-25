## Q0. What is HTML and difference between HTML and HTML5?

HTML (HyperText Markup Language) is used to structure web pages.

### Difference:
- HTML: Older version, basic structure, no advanced features
- HTML5: Latest version, supports multimedia, semantic tags, and APIs

### Example:
```html
<video controls>
  <source src="video.mp4" type="video/mp4">
</video>
Q1. What are semantic HTML tags?

Semantic tags clearly describe their purpose.

Examples:

<header>, <footer>, <article>, <section>

Importance:
Improves SEO
Better accessibility
Clean code structure
Q2. Difference between div and span
<div> = block-level element
<span> = inline element
<div>Block element</div>
<span>Inline element</span>
Q3. Block vs Inline elements
Block elements:
Start on new line
Take full width
Inline elements:
Stay in same line
Take only required space
Q4. DOCTYPE purpose

Used to define HTML version (HTML5).

<!DOCTYPE html>
Q5. id vs class
id = unique
class = reusable
<div id="header"></div>
<div class="box"></div>
Q6. HTML form
<form>
  <input type="text" placeholder="Name">
  <input type="email">
  <input type="password">
  <button>Submit</button>
</form>
Q7. Meta tags

Used for browser info + SEO.

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
Q8. alt attribute

Used for image description.

<img src="img.jpg" alt="Profile image">
Q9. Clickable image
<a href="https://google.com">
  <img src="img.jpg">
</a>
Q10. Image formats
JPG → small size, low quality loss
PNG → high quality, transparent background
SVG → scalable vector
WebP → modern, best compression
Q11. Semantic tags (HTML5)

<header>, <footer>, <section>, <article>

Q12. script, async, defer
script → blocks page
async → loads + runs immediately
defer → runs after HTML loads
Q13. Audio/Video
<audio controls>
  <source src="audio.mp3">
</audio>

<video controls>
  <source src="video.mp4">
</video>
Q14. Relative vs Absolute path
<img src="images/pic.jpg">
<img src="https://site.com/pic.jpg">
Q15. data-* attributes
<div data-id="101"></div>
Q16. Viewport meta
<meta name="viewport" content="width=device-width, initial-scale=1.0">
Q17. SEO improvement
Use headings properly
Add alt text
Use semantic tags
Add meta description
Q18. Accessibility
Use alt text
Use labels
Use semantic HTML
<label>Name</label>
<input type="text">
Q19. strong vs b, em vs i
strong = important text
b = bold only
em = emphasis
i = italic only
<strong>Important</strong>
<b>Bold</b>
<em>Emphasis</em>
<i>Italic</i>