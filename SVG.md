Scalable Vector Graphics, commonly known as SVGs, are a versatile and widely used file format in the world of digital design and web development. Unlike traditional image formats like JPEG or PNG, SVGs are not pixel-based; instead, they are vector-based, which means they are created using mathematical equations to define shapes and lines. This vector-based nature makes SVGs inherently scalable without losing quality.

**A few SVG elements:**

- `<svg>`: This is the root element of an SVG document, and it encapsulates all the other SVG elements. It defines the canvas on which your graphics are drawn and can specify attributes like width and height.

- `<rect>`: The `<rect>` element is used to draw rectangles and squares. You can specify attributes such as width, height, x and y coordinates, and corner radii to control the shape and size of the rectangle.

- `<circle>`: The `<circle>` element is used to create circles. You define its center (cx and cy attributes) and radius (r attribute) to control the size and position of the circle.

- `<line>`: This element is used to draw straight lines. You specify the starting and ending points of the line using the x1, y1, x2, and y2 attributes.

- `<ellipse>`: The `<ellipse>` element is used to draw ellipses (oval shapes). You define the center (cx and cy attributes) and radii (rx and ry attributes) to control the shape and size of the ellipse.

- `<path>`: The `<path>` element is one of the most versatile and complex SVG elements. It is used to create complex shapes and paths using commands like M (Move to), L (Line to), C (Cubic Bezier Curve), and many others. It allows you to draw custom and intricate shapes.

- `<text>`: This element is used to display text in SVG. You can define the text content and attributes like font size, font family, and positioning to control how the text is displayed.

- `<polygon>`: The `<polygon>` element is used to create closed shapes with multiple straight-line segments. You define the points attribute to specify the vertices of the polygon.

- `<polyline>`: Similar to `<polygon>`, the `<polyline>` element creates a series of connected straight-line segments, but it doesn't form a closed shape. It also uses the points attribute to define its path.

- `<g>` (Group): The `<g>` element is used to group multiple SVG elements together. This is helpful for organizing and applying transformations to a collection of shapes or objects as a single unit.

- `<use>`: The `<use>` element allows you to reuse other SVG elements within your SVG document. It references existing elements, making it easier to create repeating patterns or symbols in your graphic.

## Writing your own SVG

In [week 1](https://github.com/ninadepina/tech-track-23-24/wiki/Week%201) we had to experiment with writing our own SVG. We all got a random emoji (spoiler: I had 🎱), and had to try and recreate it. My effort can be found [here](https://codepen.io/ninadepina/full/wvNwPme).