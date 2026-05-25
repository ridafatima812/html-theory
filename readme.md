Q0. What is HTML and what is the difference between HTML and HTML5?
HTML (HyperText Markup Language) is the standard language used to create and structure web pages. It tells the browser how content like text, images, links, and videos should be displayed.
It acts like the skeleton of a website.
Difference between HTML and HTML5
Feature	HTML (Older Version)	HTML5 (Latest Version)
Multimedia Support	Needs plugins (like Flash)	Built-in audio/video support
Semantic Tags	Very limited	Strong semantic structure
Mobile Friendly	Not optimized	Fully responsive friendly
APIs	Not available	Offers APIs like localStorage
Example (HTML5 Multimedia)
<video controls>
  <source src="video.mp4" type="video/mp4">
</video>
<audio controls>
  <source src="audio.mp3" type="audio/mp3">
</audio>



Q1. What are semantic HTML tags? Why are they important?
Definition:
Semantic HTML tags are tags that clearly describe their meaning to both the browser and developer.
Instead of generic tags like <div>, semantic tags clearly define purpose.
Examples:
<header>
<footer>
<article>
<section>
<nav>
Importance:
Improves SEO (search engines understand structure better)
Improves accessibility (screen readers can understand layout)
Makes code more readable and maintainable
Example:
<header>
  <h1>My Website</h1>
</header>
<section>
  <article>
    <h2>Blog Post</h2>
    <p>This is a blog content.</p>
  </article>
</section>
<footer>
  <p>All rights reserved</p>
</footer>



Q2. Difference between <div> and <span> tags
<div>
Block-level element
Takes full width
Used for layout structure
<span>
Inline element
Takes only required space
Used for styling small text parts
Example:
<div style="background-color: lightblue;">
  This is a div block
</div>
<p>
  This is <span style="color:red;">highlighted text</span> inside paragraph.
</p>



Q3. Block-level vs Inline elements
Block-level elements:
Start on a new line
Take full width
Examples: <div>, <p>, <h1>
Inline elements:
Do not start on new line
Take only necessary space
Examples: <span>, <a>, <strong>
Example:
<div>This is block</div>
<div>This is another block</div>
<span>Inline 1</span>
<span>Inline 2</span>



Q4. Purpose of DOCTYPE declaration
Explanation:
<!DOCTYPE html> tells the browser that the document is written in HTML5.
It ensures:
Correct rendering
Standards mode (not quirks mode)
Example:
<!DOCTYPE html>
<html>
<head>
  <title>Page</title>
</head>
<body>
  Hello World
</body>
</html>



Q5. Difference between id and class
id:
Unique (only one element)
Used for single element styling or JS targeting
class:
Can be reused on multiple elements
Used for grouping elements
Example:
<div id="header">This is unique header</div>
<div class="box">Box 1</div>
<div class="box">Box 2</div>



Q6. How do you create a form? Common input types
HTML Form:
A form is used to collect user input.
Example:
<form>
  <label>Name:</label>
  <input type="text" placeholder="Enter name">
  <label>Email:</label>
  <input type="email" placeholder="Enter email">
  <label>Password:</label>
  <input type="password">
  <input type="submit" value="Submit">
</form>
 Common input types:
text
email
password
number
checkbox
radio
date



Q7. What are meta tags?
Explanation:
Meta tags provide information about the webpage to browsers and search engines.
Example:
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="HTML tutorial page">
Use:
SEO optimization
Responsive design
Character encoding



Q8. Purpose of alt attribute in img tag
Explanation:
alt provides alternative text if image fails to load.
Also important for:
Accessibility (screen readers)
SEO ranking
💻 Example:
<img src="profile.jpg" alt="Profile picture of user">



Q9. How to make image clickable?
Explanation:
Wrap image inside anchor <a> tag.
Example:
<a href="https://google.com">
  <img src="image.jpg" alt="Click image">
</a>



Q10. JPG vs PNG vs SVG vs WebP
JPG:
Small size
Loses quality (compression)
PNG:
High quality
Supports transparency
SVG:
Vector format
Scalable without losing quality
WebP:
Modern format
Best compression + quality balance



Q11. Semantic HTML5 tags
Tags:
<header> → top section
<footer> → bottom section
<section> → page section
<article> → independent content
Example:
<header>Header Section</header>
<section>
  <article>Blog content here</article>
</section>
<footer>Footer Section</footer>



Q12. Script vs async vs defer
script:
Blocks HTML parsing until script loads.
async:
Loads script asynchronously and executes immediately.
defer:
Loads script asynchronously but executes after HTML parsing.
Example:
<script src="app.js"></script>
<script async src="app.js"></script>
<script defer src="app.js"></script>



Q13. Embed audio and video in HTML5
Example:
<audio controls>
  <source src="music.mp3" type="audio/mp3">
</audio>
<video controls width="300">
  <source src="video.mp4" type="video/mp4">
</video>



Q14. Relative vs Absolute paths
Relative path:
File location relative to current folder
Absolute path:
Full URL or full system path
Example:
<!-- Relative -->
<img src="images/photo.jpg">
<!-- Absolute -->
<img src="https://example.com/photo.jpg">



Q15. Data attributes (data-*)
Explanation:
Used to store custom data in HTML elements.
Example:
<div data-user="101" data-role="admin"></div>
Usage:
Accessed in JavaScript for dynamic features.



Q16. Viewport meta tag
Explanation:
Makes website responsive on mobile devices.
Example:
<meta name="viewport" content="width=device-width, initial-scale=1.0">


Q17. Improve SEO using HTML
Methods:
Use semantic tags
Use proper heading structure
Add meta description
Add alt text to images
Example:
<h1>Main Title</h1>
<p>Page description</p>
<img src="img.jpg" alt="SEO image">



Q18. Accessibility best practices
Explanation:
Making websites usable for all users including disabled users.
Practices:
Use alt text
Use labels in forms
Use semantic tags
Maintain contrast
Example:
<label for="name">Name:</label>
<input id="name" type="text">



Q19. Strong vs b and em vs i
Difference:
<strong> → important meaning (SEO + screen readers)
<b> → just bold styling
<em> → emphasized meaning
<i> → just italic styling
Example:
<strong>Important Text</strong>
<b>Bold Text</b>
<em>Emphasized Text</em>
<i>Italic Text</i>