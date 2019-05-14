### 5/14/2019
**DOCUMENTATION - _final project submission_**
> The Hole Code

https://github.com/akoshy21/Donut-County-Remastered/blob/master/DC%20Prototype/Assets/Scripts/Hole%20Scripts/HoleManager.cs

>The Castle

<div align="CENTER"> <img src="https://66.media.tumblr.com/bfe28f7ea83523aee8c1430ed21ea2bf/tumblr_pri7hiXszT1ue8ob3o1_1280.png" width="50%">


</div>


> Hole Movement System

So, initially we'd had a very simple method of hole movement. We would raycast to find where the mouse was pointed on the scene, and had a very simple transform.position function to shift the hole there. Then, we wanted to create boundaries for where the hole could go and not go. Unfortunately, transform.position doesn't really relate to the physics system, so we had to come at it from a new angle. There were also some problems with having a collider that was the right size.

So we created a new object called 'Hole Leader' that had a collider that was the right size, and created a small coded movement system that caused the Hole to follow the hole leader. The hole leader would collide with things in the hole's stead, and allowed us to help make better bounds.

