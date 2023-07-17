
# Design FAQ

This FAQ indicates the rationale for the proposed design of [Mathemagical.js](https://github.com/Mathemagical-Community/Mathemagical.js). The current page is part of the broader [documentation of the Mathemagical prototype](./). Since the subject of this section is library design and development, rather than library usage, some familiarity with software design practices is assumed.

## Environment

<details>
<summary>
<b>Will Mathemagical provide a canvas object model, analogous to the Document Object Model (DOM)?</b>
</summary>
This may make sense, given Mathemagical's overall object-oriented approach. In the long run, we may take inspiration from existing libraries such as Konva.js.
</details>

<details>
<summary>
<b>Why have separate classes for different types of coordinate systems?</b>
</summary>
Having separate classes for different types of coordinate systems seems consistent with <a href = "https://en.wikipedia.org/wiki/SOLID">SOLID development</a>. It also reduces the number of parameters that need to be passed in when creating the windows.
</details>

<details>
<summary>
<b>Why have a single class for both 2D and 3D Cartesian coordinates?</b>
</summary>
The 2D and 3D Cartesian windows overlap a lot; also, having them belong to a single class would be consistent with p5’s <code>createCanvas()</code> and <code>createGraphics()</code>, which accept an optional 2D or 3D renderer parameter.
</details>

<details>
<summary>
<b>Can <code>.background()</code> and <code>.border()</code> accept objects as parameters?</b>
</summary>
Yes. This is consistent with p5’s <a href = "https://p5js.org/reference/#/p5/background"><code>background()</code></a>. Since <code>border()</code> doesn’t exist in p5, Mathemagical provides a Mathemagical border object, which can be created with <code>.createBorder()</code>.
</details>

## Drawing

<details>
<summary>
<b>Are drawing objects based on any kind of general model?</b>
</summary>
<p>Currently, yes. The prototype library uses a simple vertex-based model. For example, a square is represented as a sequence of four vertices. This has many benefits:
<ul>
<li>We have the option of applying transforms directly to individual objects, rather than the entire canvas.</li>
<li>We can have separate update and render commands; this works well with the p5 draw loop and allows different updates for animations and interactions to be applied before rendering.</li>
<li>We can support a variety of other features, including <a href = "https://docs.manim.community/en/stable/tutorials/building_blocks.html?highlight=next_to#placing-mobjects">Manim’s methods for placing objects</a>, such as <code>next_to</code>; tracing or homotopy animations; interactively applied transforms; and built-in listeners for hover events.</li>
</ul>
</p>

An interesting trade-off is that native p5 shapes are drawn with the usual syntax, but the implementation is different. For example, calling the graph window's <code>square()</code> method does not actually invoke p5's <code>square()</code> function. We currently render a square by including its vertices inside the more general <code>beginShape()</code>/<code>endShape()</code> commands, in order to account for any transformations to its vertices.
</details>

<details>
<summary>
<b>Why create objects to represent existing p5 primitives?</b>
</summary>
Using the same object-oriented approach for all drawings allows us to provide a consistent interface: <code>createPoint()</code> and <code>createArrow()</code> work the same way.
</details>

<details>
<summary>
<b>Is it possible to draw Mathemagical shapes by passing in individual arguments instead of objects?
</b>
</summary>

<p>Yes. All drawing commands for p5 shapes and Mathemagical shapes will accept two kinds of input: individual arguments and objects. Individual arguments will be more familiar to most p5 users, and objects will be more flexible. Both will be supported within the same interface, just as p5’s <code>point()</code> supports individual arguments for the coordinates or a single vector argument.</p>

<p>Also, for each drawing object, the render function and constructor function will accept the same individual parameters (e.g. <code>w.point(x, y)</code> and <code>w.createPoint(x, y)</code>). (If individual arguments are passed to a drawing function, then they’ll be passed to an object constructor internally.)</p>
</details>

<details>
<summary>
<b>Are there trade-offs to adding object-oriented drawing (<code>square(mySquare)</code>) to p5's interface (<code>square(x, y, s)</code>)?</b>
</summary>
<p>There is one issue we’ve observed. In order to make p5’s interface work in a custom graph window <code>w</code>, we need to have rendering methods like <code>w.point()</code>. However, in object-oriented programming, there are benefits to encapsulating the rendering methods with the objects being rendered, with syntax like <code>myPoint.render()</code>. We could invoke these object-level rendering methods from a single method of the window class, with syntax like <code>w.draw(myPoint)</code>. But, we want to provide an interface that’s consistent with p5’s.</p>

<p>Our solution is to define <code>.render()</code> methods in the classes for the individual drawing objects, and then register wrapper functions on the graph window’s prototype. In other words, the user can call <code>w.point()</code>, but this just tells the library to call <code>myPoint.render()</code>. This is consistent with p5’s interface, it maintains encapsulation, and it’s extensible. The trade-off is that the codebase needs to include wrapper functions that aren’t necessary with the <code>w.draw(myPoint)</code> approach.</p>
</details>

<details>
<summary>
<b>Why provide a <code>.set()</code> method with the same parameters as the object constructors?</b>
</summary>
Animations and interactions may require properties to be modified after the initial object construction. A <code>.set()</code> method allows them to be modified in the same way that they were originally set. This is also consistent with the <code>.set()</code> method of <code>p5.Vector</code> objects. Properties not specified during the initial object construction can be modified with their own setters using p5 syntax (e.g. stroke can be set with <code>.stroke()</code>).
</details>

<details>
<summary>
<b>Would it be better to create objects with syntax like <code>createCircle()</code>, instead of <code>w.createCircle()</code>?</b>
</summary>
<p>We currently plan to support both types of commands, with different meanings attached to each:
<ul>
<li>Creating a circle with <code>createCircle()</code> means it’s created without specifying a graph window, so it’s a <i>model object</i>. It has mathematical properties like a center and a radius, and methods that compute properties like area and circumference.</li>

<li>Creating a circle with <code>w.createCircle()</code> means it’s created in a graph window for drawing, so it’s a <i>drawing object</i>. In addition to mathematical properties, it has physical properties like a color, a thickness, and a position that we can point to.</li>
</ul>
</p>

<p>In this approach, <a href = "https://p5js.org/reference/#/p5.Vector">p5 vectors</a> can be neatly classified as model objects, and drawing objects can be analogized to DOM elements created with <a href = "https://developer.mozilla.org/en-US/docs/Web/API/Document/createElement">document.createElement()</a>. Another benefit to the current approach is that we don’t need to pass in a graph window to <code>w.createCircle()</code>, so it can take the same parameters as p5’s <code>circle()</code>.</p>

<p>This does leave the question of whether to create animation and interaction objects with syntax like <code>w.createRotation()</code>, <code>createRotation()</code>, or both. When animation and interaction objects give updates or inputs to a drawing object, they’ll have access to that drawing object’s graph window, so it may not be necessary to attach these to a particular window when they’re created. For now, we’ve used the <code>w.createRotation()</code> syntax, in order to provide an interface that’s as uniform as possible across drawing objects, animation objects, and interaction objects.</p>
</details>

## Animation
We'll add any significant questions about the design of animation objects here, as they arise.

## Interaction
<details>
<summary>
<b>How does the proposed event-handling interface compare to the browser’s event handling APIs?</b>
</summary>
<p>The event-handling APIs built into the browser have the syntax 
<code>eventTarget.addEventListener(type, listener, options)</code>. Our interface has the syntax <code>drawingObject.takeInput(interactionObject)</code>.</p>

<p>
We see several advantages to our proposed interface:
<ol> 
<li>The main components of Mathemagical.js are drawing, animation, and interaction. A consistent, object-oriented approach to all three components improves the user experience.</li>
<li>The current design accommodates the same type of usage as the browser APIs: replace <code>eventTarget.addEventListener</code> with <code>drawingObject.takeInput</code> and replace <code>type, listener, options</code> with an <code>interactionObject</code> that encapsulates those inputs.</li>
<li>Interaction objects combine flexibility with simplicity. They can store a lot of information about the interaction, so the user doesn’t need to pass in long parameter lists (which are hard to remember) or object literals (which require beginners to learn additional syntax).</li>
</ol>
</p>
</details>

<details>
<summary>
<b>Why not use parallel names, like <code>objectIsHovered</code> and <code>objectHovered</code>, or <code>hoverDetector</code> and <code>hoverResponder</code>?</b>
</summary>
<p>The p5 library has event handlers with names like <code>mousePressed</code>, and we’d like our naming scheme to be consistent with p5’s, so that rules out <code>hoverDetector</code> and <code>hoverResponder</code>.</p>

<p>The name <code>objectIsHovered</code> is problematic because users will expect it to return a Boolean; in our usage, it would only set the event handler. Moreover, in p5, the only function with a similar name is <code>keyIsDown</code>, and that accepts the key to check for as an input, rather than accepting a callback function.</p>

<p>We've opted to use the name <code>setObjectIsHovered()</code>, to make it clear that the function only sets the listener and does not return a Boolean. For the event handler, the name <code>setObjectHovered</code> would also make sense, but it would introduce an inconsistency with p5’s interface. Fortunately, there is an advantage to including “set” only in the names of the event listeners: it provides an extra cue for distinguishing event listeners from event handlers.</p>
</details>