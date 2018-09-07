# How does it work?
Thomas is made out of 3 projects, each running its own programming language.

## ThomasCore
ThomasCore is the Core of the game engine. It uses C++ and is refered to as "native code". It contains the meat of the engine such as rendering and physics.
### Structure
* Editor:
Contains classes associated with the editor that uses special rendering, Gizmos and grid etc... 
* Graphics:
Contains the main parts of the render code.
* Objects:
Contains the entity component system and all native components.
* Resource:
Contains resources that are loaded from the computer. Models, audio, texture, shaders etc...
* Utils:
Utility classes that provides helpfull function to directX and stuff

## ThomasEngine
Here lies the main update and rendering loop of the engine (thomasManaged). It also contains all the code that is needed to "glue" classes to C#. It is written in C++/CLI, it looks like C++ in many ways but differs a bit.

### Structure.
The structure is very similar to ThomasCore as it contains a lot of glue code.
* Attributes:
Contains custom attributes that is used for scripts.
* Math:
Contains glue code for specific math types like vector, quaternion etc...
* Object:
Contains the C++/CLI part of the entity component system and all the glued components from ThomasCore.
It is in these files most of the real component system exists and its from here the C# scripts will get other components.
* Resource:
Contains the C++/CLI part of the resource system. Most of the resource managing part of the code exists here.

## ThomasEditor
Here all the editor code exists. It is written in C# and uses WPF for the graphical interface.
It communicated with thomasEngine that communicates with ThomasCore.
### Structure
* Elements:
Contains different elements of the GUI that is separated from one another.
* Inspectors:
Contains the custom inspectors that exists to view objects from the engine.
* Utils:
Pure C# classes to help with stuff like creating visual studio solutions blabla.


## Example
The following is an example of a native component(ThomasCore) that has been made avaiable to use in scripts and the engine.

C++ part:
```
class Camera : public Component
{
private:
//private functions...
public:
Camera();
Camera(bool dontAddTolist);
~Camera();
math::Matrix GetViewMatrix();
math::Matrix GetProjMatrix();
math::Matrix GetViewProjMatrix();
math::Vector3 GetPosition();
math::Vector3 GetDirection();
				
math::Ray ScreenPointToRay(math::Vector2 point);

float GetFov();
void SetFov(float fov);

float GetNear();
void SetNear(float viewNear);

float GetFar();
void SetFar(float viewFar);

math::Viewport GetViewport();
void SetViewport(math::Viewport viewport);
void SetViewport(float x, float y, float width, float height);

				
private:
//Private members
};
```
You then need to glue the code with C++/CLI. Only the members that you actually want to be accessible from the scripts need to be glued.
A getter/setter function combo can be converted into a "property". To make a member be editable from the editor inspector it needs to be a property.
C++/CLI part:
```
public ref class Camera : public Component
{
public:
Camera() : Component(new thomas::object::component::Camera()) {};

[BrowsableAttribute(false)]
property Matrix4x4 viewMatrix
{
	Matrix4x4 get() { return Matrix4x4(((thomas::object::component::Camera*)nativePtr)->GetViewMatrix()); }
}

[BrowsableAttribute(false)]
property Matrix4x4 projectionMatrix
{
	Matrix4x4 get() { return Matrix4x4(((thomas::object::component::Camera*)nativePtr)->GetProjMatrix()); }
}

[BrowsableAttribute(false)]
property Vector3 position
{
	Vector3 get() { return Vector3(((thomas::object::component::Camera*)nativePtr)->GetPosition()); }
}

[DisplayNameAttribute("Field Of View")]
property float fieldOfView
{
	float get() { return ((thomas::object::component::Camera*)nativePtr)->GetFov(); }
	void set(float value) { ((thomas::object::component::Camera*)nativePtr)->SetFov(value); }
}

[DisplayNameAttribute("Near Plane")]
property float nearPlane
{
	float get() { return ((thomas::object::component::Camera*)nativePtr)->GetNear(); }
	void set(float value) { ((thomas::object::component::Camera*)nativePtr)->SetNear(value); }
}

[DisplayNameAttribute("Far Plane")]
property float farPlane
{
	float get() { return ((thomas::object::component::Camera*)nativePtr)->GetFar(); }
	void set(float value) { ((thomas::object::component::Camera*)nativePtr)->SetFar(value); }
}

};
```