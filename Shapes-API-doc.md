## class Solid
- #constructor(_scene_)
_to be completed_
The Solid class contains three methods that take arguments (scaled float values) corresponding to the strength of sound waves over a particular range of frequencies. 
#### changeScale method: 
* takes one argument (sizeScaler) that controls the size of the shape, and scales the shapes proportionally along its x, y and z axes. The relationship between the scaling value and the increase/decrease with where the shapes face/faces intersect with the three axes is linear.
```
  changeScale(sizeScaler) {
    this.shape.scale.x = sizeScaler;
    this.shape.scale.y = sizeScaler;
    this.shape.scale.z = sizeScaler;
    return this.shape.scale
  }
```
#### changeOpacity method: 
* takes one argument (scalingValue), a decimal between 0 and 1 that controls the opacity. 0 is transparent and 1 therefore completely opaque with full colour values. 
```
  changeOpacity(scalingValue) {
    this.material.transparent = true;
    this.material.opacity = scalingValue;
    return this.material.opacity;
  }
```
#### changePosition method 
* takes three integer values, which determine the position of the shape in 3 dimensional space on our canvas. They determine the x, y and z values for the centre point of the solid in question.
```
  changePosition(posX, posY, posZ) {
    this.shape.position.x = posX;
    this.shape.position.y = posY;
    this.shape.position.z = posZ;
    return this.shape.position
  }
```
 
## class Cube 
- #constructor(_width, height, depth, positionX, positionY, positionZ, scene_)
### inherits from Solid
_to be completed_
## class Sphere 
- #constructor(_radius, positionX, positionY, positionZ, scene_)
### inherits from Solid
_to be completed_
## class Tetra 
- #constructor(_radius, positionX, positionY, positionZ, scene_)
### inherit from Solid
_to be completed_