📘 Q0. What is HTML and Difference Between HTML and HTML5?

HTML (HyperText Markup Language) is the standard markup language used to create and structure web pages. It tells the browser how content should appear on the screen.

HTML uses different tags like headings, paragraphs, images, links, forms, and tables to build webpages.

🔍 Difference Between HTML and HTML5
HTML	HTML5
Older version of HTML	Latest version of HTML
Limited multimedia support	Built-in audio & video support
No semantic tags	Supports semantic tags
Required plugins like Flash	No external plugins needed
Less mobile-friendly	Mobile-friendly
💻 Example (HTML5 Video Tag)
<video controls>
  <source src="video.mp4" type="video/mp4">
</video>
📘 Q1. What are Semantic HTML Tags?

Semantic tags are HTML tags that clearly describe their meaning and purpose.

Instead of using generic tags like <div>, semantic tags explain the content structure.

✅ Examples of Semantic Tags
<header></header>
<footer></footer>
<section></section>
<article></article>
<nav></nav>
⭐ Importance of Semantic Tags
Improves SEO
Better accessibility
Makes code cleaner
Easier to understand
📘 Q2. Difference Between <div> and <span>
<div>	<span>
Block-level element	Inline element
Takes full width	Takes required width only
Used for large sections	Used for small text styling
💻 Example
<div>This is a block element</div>

<span>This is an inline element</span>
📘 Q3. Block vs Inline Elements
🔹 Block Elements
Start on a new line
Take full width
Examples: <div>, <p>, <h1>
<div>Block Element</div>
<p>Paragraph</p>
🔹 Inline Elements
Stay in the same line
Take only necessary width
Examples: <span>, <a>, <b>
<span>Inline</span>
<a href="#">Link</a>
📘 Q4. What is the Purpose of DOCTYPE?

<!DOCTYPE html> tells the browser that the document uses HTML5.

It helps the browser render the page correctly.

💻 Example
<!DOCTYPE html>
📘 Q5. Difference Between id and class
id	class
Unique	Reusable
Used once	Used multiple times
Selected using # in CSS	Selected using . in CSS
💻 Example
<div id="header"></div>

<div class="box"></div>
📘 Q6. HTML Form

HTML forms are used to collect user input.

💻 Example
<form>
  <input type="text" placeholder="Name">

  <input type="email" placeholder="Email">

  <input type="password" placeholder="Password">

  <button>Submit</button>
</form>
📘 Q7. What are Meta Tags?

Meta tags provide information about the webpage to browsers and search engines.

They help with SEO and responsive design.

💻 Example
<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">
📘 Q8. What is the alt Attribute?

The alt attribute provides alternative text for images.

It improves accessibility and SEO.

💻 Example
<img src="img.jpg" alt="Profile Image">
📘 Q9. How to Make an Image Clickable?

Wrap the image inside an anchor <a> tag.

💻 Example
<a href="https://google.com">
  <img src="img.jpg" alt="Google Image">
</a>
📘 Q10. Different Image Formats
Format	Purpose
JPG	Small size with slight quality loss
PNG	High quality with transparency
SVG	Scalable vector graphics
WebP	Modern format with better compression
📘 Q11. Semantic Tags in HTML5

HTML5 introduced semantic tags to improve structure and readability.

✅ Common Semantic Tags
<header></header>

<footer></footer>

<section></section>

<article></article>

<nav></nav>
📘 Q12. Difference Between script, async, and defer
Type	Description
script	Blocks HTML parsing
async	Loads and runs immediately
defer	Runs after HTML loading
💻 Example
<script src="app.js"></script>

<script async src="app.js"></script>

<script defer src="app.js"></script>
📘 Q13. Audio and Video in HTML5

HTML5 supports multimedia without external plugins.

💻 Audio Example
<audio controls>
  <source src="audio.mp3">
</audio>
💻 Video Example
<video controls>
  <source src="video.mp4">
</video>
📘 Q14. Relative vs Absolute Path
Relative Path	Absolute Path
Local file path	Full website URL
Used within project	Used for external resources
💻 Example
<!-- Relative Path -->
<img src="images/pic.jpg">

<!-- Absolute Path -->
<img src="https://site.com/pic.jpg">
📘 Q15. What are data-* Attributes?

Custom attributes used to store extra information.

💻 Example
<div data-id="101"></div>
📘 Q16. Viewport Meta Tag

Used for responsive web design on mobile devices.

💻 Example
<meta name="viewport" content="width=device-width, initial-scale=1.0">
📘 Q17. How to Improve SEO in HTML?
✅ SEO Best Practices
Use proper heading tags
Add image alt text
Use semantic HTML tags
Add meta descriptions
Write clean code
📘 Q18. Accessibility in HTML

Accessibility makes websites usable for everyone.

✅ Accessibility Techniques
Use alt text
Use labels in forms
Use semantic HTML
Maintain proper heading order
💻 Example
<label>Name</label>

<input type="text">
📘 Q19. Difference Between strong vs b, and em vs i
Tag	Purpose
<strong>	Important text
<b>	Bold text only
<em>	Emphasized text
<i>	Italic text only
💻 Example
<strong>Important</strong>

<b>Bold</b>

<em>Emphasis</em>

<i>Italic</i>