**Title:** HTML Lists, Links & Images Study Guide

**Subject:** Web Development — Phase 1: HTML Foundations

**Topics:**

* Ordered and Unordered Lists (\<ol\>, \<ul\>, \<li\>)  
* Valid Nested List Structure (Review Focus)  
* Hyperlinks (\<a\>), href Attributes, and Inline Flow  
* External URLs vs. Relative Local File Paths  
* Void Elements and Embedding Images (\<img\>, src, alt) (Review Focus)  
* HTML Comments (\<\!-- \--\>) and VS Code Auto-Formatting

**Summary:** A focused review of HTML lists, hyperlinks, images, and code organization tools—reinforcing your strong grasp of relative file paths, alt accessibility attributes, and inline elements while clarifying the two concepts you missed on QuizFlex: nesting sub-lists *inside* parent \<li\> tags and how browsers treat void elements like \<img\>.

**Key Concepts:**

* **Ordered vs. Unordered Lists (\<ol\> & \<ul\>):** Use \<ul\> for bulleted lists where item order does not matter, and \<ol\> for numbered steps where sequence matters. Both list containers only permit \<li\> (list item) elements as their direct children—leave visual marker styling (such as Roman numerals or custom bullets) to CSS.  
* **Valid Nested List Structure (Review Focus):** To create a sub-list under an item, place the nested \<ul\> or \<ol\> **inside** the parent \<li\> tag before its closing \</li\> tag (for example, \<ul\>\<li\>Bantam\<ul\>\<li\>Silkie\</li\>\</ul\>\</li\>\</ul\>). Placing a \<ul\> directly inside another \<ul\> after \</li\> violates list nesting rules.  
* **Void Elements & Images (\<img\>) (Review Focus):** Unlike container elements (\<p\>, \<a\>, \<li\>), \<img\> is a **void element** that has no closing \</img\> tag and cannot hold text or child elements inside it. If someone writes \<img src="logo.png"\>Company Logo\</img\>, the browser renders logo.png as a standalone void element, ignores the closing tag, and displays Company Logo as plain text beside it.  
* **Image src and alt Attributes:** The src attribute specifies the image location (either a relative local file path like pictures/stevie.jpg or an external URL), while alt provides a text description read aloud by screen readers and shown as fallback text if the image fails to load.  
* **Anchor Tags (\<a\>), href, and Inline Flow:** Anchor elements create clickable hyperlinks via the href attribute. Because \<a\> is an **inline** element, it flows smoothly within a sentence without forcing line breaks before or after it.  
* **External URLs vs. Relative Local Paths:** Links to external websites must include the protocol (such as https\://www\.google.com). Writing href="google.com" without https\:// instructs the browser to look for a local file named google.com in the current project folder, just like href="chickens.html" navigates to a sibling file in the same folder.  
* **HTML Comments & VS Code Formatting:** Wrapping notes in \<\!-- ... \--\> lets you leave reminders in source code that the browser ignores when rendering the page. Likewise, VS Code's **Format Document** (Shift \+ Alt \+ F / Shift \+ Option \+ F) cleans up indentation for readability without altering the rendered webpage.

**Vocabulary List:**

* **Void Element:** An HTML element (such as \<img\>) that cannot contain any inner text or child elements and therefore has no closing tag.  
* **Relative Path:** A file path resolved relative to the current HTML document's folder location (e.g., chickens.html or pictures/stevie.jpg) rather than a full https\:// web address.  
* **Inline Element:** An element (such as \<a\> or \<b\>) that stays within the normal horizontal flow of text without starting on a new line.  
* **Attribute:** Extra configuration information placed inside an element's opening tag using name="value" syntax (such as href="...", src="...", or alt="...").  
* **alt Attribute:** An \<img\> attribute providing descriptive alternative text for assistive screen readers and fallback display when an image cannot load.  
* **HTML Comment:** Non-rendered developer notes enclosed between \<\!-- and \--\> that browsers ignore during visual rendering.

**Key Questions:**

* Why is \<ul\>\<li\>Bantam\</li\>\<ul\>\<li\>Silkie\</li\>\</ul\>\</ul\> invalid HTML, and how should you rewrite it so the sub-list is properly nested?  
* How does Chrome render \<img src="banner.png"\>Welcome\</img\>, and why does it behave that way?  
* Why does clicking \<a href="example.com"\>Visit\</a\> in a local HTML file fail to open the external website?  
* What are the two main roles of the alt attribute on an \<img\> element?  
* Does running VS Code's **Format Document** change how your lists, links, and images appear on screen in Chrome? Why or why not?