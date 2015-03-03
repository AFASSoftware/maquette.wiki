Maquette supports 2 techniques to do animations, CSS transitions and VelocityJS.

Both techniques are equally capable of delivering smooth sixty frames per second animations. Both techniques also profit from hardware acceleration equally. If you are unsure which technique to choose, we recommend VelocityJS. In general, VelocityJS is easier to learn, has more possibilities and fewer quirks. Follow these instructions to animate transitions using VelocityJS:

- Add the [velocity.js](http://julian.com/research/velocity/) and maquette's velocityTransitions.js to the page (using script tags or requireJS)
- Add the `transitions: velocityTransitions` option to the projector.
- Add enterAnimation and exitAnimation properties to the nodes that need to be animated.
  The value for this property is the first argument for the velocity.animate function. 
  You can use "slideDown" as enterAnimation and "slideUp" as exitAnimation for example.
- Enjoy!

