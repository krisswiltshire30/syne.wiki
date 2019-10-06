## class Solid
###### A new solid object can be created by calling Solid with one parameter, a THREE scene object, _scene_
 ``` solidObject = new Solid(scene); ```
This will create a new object with state defined by a THREE scene object instantiated when our canvas is set up, which attach our object to a scene within a canvas, and a THREE meshNormalMaterial(of THREEs material base class) that map over the normal vectors of the solid object once they are set. Wireframe is set to true upon instantiation (default false)
_initially no volume to map over_

The Solid class contains three methods that take arguments (float values between 0 & 1) representative of a sliding scale between the mininum and maximum value of a generic property. This properties changing values are to be visualised in 3D space by calling these methods on the solid.

_I think eventually it will be 0 -> 1 or a corresponding percentage value?_ *remove*

#### changeScale method: 
* takes one argument (sizeScaler) that controls the size of the shape, and scales the shapes proportionally along its x, y and z axes. The relationship between the scaling value and the change in distance between the shapes centre and where the face/vertices intersect the three axes is linear.
```
 shapeObject.changeScale(sizeScaler);
//returns Vector3 object(three values) which set the size of the object relative to its original Vector3 values (1, 1, 1)
```
#### changeOpacity method: 
* takes one argument (scalingValue), a decimal between 0 and 1 that controls the opacity. 0 is transparent and 1 therefore completely opaque with full colour values. This will set the MeshNormalMaterial objects opacity value, which is what wraps the shape the methods called on. 
```
shapeObject.changeOpacity(0.5);
//returns shapeObject.material.opacity (now set to 0.5 in this scenario);
```
#### changePosition method 
* takes three integer values, which determine the position of the shape in 3 dimensional space on our canvas. They determine the x, y and z values for the centre point of the shape in question. The return value of this function is a THREE.Vector3 object, with x, y, and z values passed as parameters (the integer values passed into changePosition) 
```
shapeObject.changePosition(posX, posY, posZ);   
//returns shapeObject.position (a THREE.vector3 object with posX, posY and posZ as parameters determining new position of shape)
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