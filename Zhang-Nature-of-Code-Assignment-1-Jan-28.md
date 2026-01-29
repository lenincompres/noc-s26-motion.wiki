var xoff1 = 0;
var xoff2 = 10000;

function setup() {
  createCanvas(400, 400);
}

function draw() {
  background(20, 20);
  
  var x = map(noise(xoff1), 0, 1, 0, width);
  var y = map(noise(xoff2), 0, 1, 0, height);
  
  var distance = dist(x, y, mouseX, mouseY);
  
  if (distance < 50) {
    fill(255, 0, 0);
    x += random(-5, 5);
    y += random(-5, 5);
  } else {
    fill(225);
  }
  
  xoff1 += 0.01;
  xoff2 += 0.01
  
  rect(x, y, 25, 25)
}

/*
I basically went through the first few coding train videos and followed the tutorials on using the perlin noise.
On top of the coding train's code, I changed a few things
  change the opacity of the background, creating a trail effect
  added an effect where the rectangle will turn red and make random moves when the mouse is close

Overall just experiementing with perlin noise and similar concepts.
The effect is quite nice

Thinking about how I can implement perlin noise in future projects.
*/