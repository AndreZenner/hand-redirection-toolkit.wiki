[![Mermaidgraph World Warping](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzljYzdjZTtcblxuJSVmbG93Y2hhcnRcbkFbSGFuZFJlZGlyZWN0b3JdIC0tPiBCW0JvZHlXYXJwaW5nXVxuQSAtLT4gQ1tXb3JsZFdhcnBpbmddXG5BIC0tPiBEW0ludGVycG9sYXRpb25dXG5cbkIgLS0-IEIxW0JvZHlXYXJwaW5nIEFwcHJvYWNoZXNdXG5DIC0tPiBDMltSb3RhdGlvbmFsXVxuQyAtLT4gQzNbVHJhbnNsYXRpb25hbF1cbkMgLS0-IEM0W1JvdGF0aW9uYWwgKyBUcmFuc2xhdGlvbmFsXVxuRCAtLT4gRDFbSW50ZXJwb2xhdGlvbiBBcHByb2FjaGVzXVxuXG4lJVN0eWxlXG5jbGFzcyBDIGNsYXNzQ3VycmVudDsiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCIsInRoZW1lVmFyaWFibGVzIjp7Im5vZGVCb3JkZXIiOiIjOTQ5NDkyIiwibm9kZVRleHRDb2xvciI6IiMyNzQwNTkifX0sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzljYzdjZTtcblxuJSVmbG93Y2hhcnRcbkFbSGFuZFJlZGlyZWN0b3JdIC0tPiBCW0JvZHlXYXJwaW5nXVxuQSAtLT4gQ1tXb3JsZFdhcnBpbmddXG5BIC0tPiBEW0ludGVycG9sYXRpb25dXG5cbkIgLS0-IEIxW0JvZHlXYXJwaW5nIEFwcHJvYWNoZXNdXG5DIC0tPiBDMltSb3RhdGlvbmFsXVxuQyAtLT4gQzNbVHJhbnNsYXRpb25hbF1cbkMgLS0-IEM0W1JvdGF0aW9uYWwgKyBUcmFuc2xhdGlvbmFsXVxuRCAtLT4gRDFbSW50ZXJwb2xhdGlvbiBBcHByb2FjaGVzXVxuXG4lJVN0eWxlXG5jbGFzcyBDIGNsYXNzQ3VycmVudDsiLCJtZXJtYWlkIjp7InRoZW1lIjoiZGVmYXVsdCIsInRoZW1lVmFyaWFibGVzIjp7Im5vZGVCb3JkZXIiOiIjOTQ5NDkyIiwibm9kZVRleHRDb2xvciI6IiMyNzQwNTkifX0sInVwZGF0ZUVkaXRvciI6ZmFsc2V9)

The idea of world warping is to shift the virtual world, such that the virtual target and the real target align. Applying this shift instantly would be very disturbing for a user so the goal of world warping is to apply this transformation unnoticedly frame by frame.

World Warping is typically used in context of redirected walking. The idea to use World Warping in a Hand Redirection scenario has been proposed by [Azmandian et al.](https://dl.acm.org/doi/10.1145/2858036.2858226). They have tested the concept of world warping in a Hand Redirection setup. We tried to recreate this Hand Redirection technique with the general [concept of Redirected Walking](https://diglib.eg.org/handle/10.2312/egs20011036) mind.

In our toolkit, we implemented various approaches:

- [Rotational](#rotational)
- [Translational](#translational)
- [Rotational & Translational](#rotational-and-translational)

## Rotational

[![Mermaidgraph World Warping Rotational](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzljYzdjZTtcblxuJSVmbG93Y2hhcnRcbkJbLi4uXSAtLT5cbkNbV29ybGQgV2FycGluZ11cblxuQyAtLT4gQzJbUm90YXRpb25hbF1cbkMgLS0-IEMzW1RyYW5zbGF0aW9uYWxdXG5DIC0tPiBDNFtSb3RhdGlvbmFsICYgVHJhbnNsYXRpb25hbF1cblxuJSVTdHlsZVxuY2xhc3MgQzIgY2xhc3NDdXJyZW50O1xuIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQiLCJ0aGVtZVZhcmlhYmxlcyI6eyJub2RlQm9yZGVyIjoiIzk0OTQ5MiIsIm5vZGVUZXh0Q29sb3IiOiIjMjc0MDU5In19LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzljYzdjZTtcblxuJSVmbG93Y2hhcnRcbkJbLi4uXSAtLT5cbkNbV29ybGQgV2FycGluZ11cblxuQyAtLT4gQzJbUm90YXRpb25hbF1cbkMgLS0-IEMzW1RyYW5zbGF0aW9uYWxdXG5DIC0tPiBDNFtSb3RhdGlvbmFsICYgVHJhbnNsYXRpb25hbF1cblxuJSVTdHlsZVxuY2xhc3MgQzIgY2xhc3NDdXJyZW50O1xuIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQiLCJ0aGVtZVZhcmlhYmxlcyI6eyJub2RlQm9yZGVyIjoiIzk0OTQ5MiIsIm5vZGVUZXh0Q29sb3IiOiIjMjc0MDU5In19LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

We rotate the world, until the virtual target <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+P_%7Bvt%7D" 
alt="P_{vt}"> and the real target <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+P_%7Brt%7D" 
alt="P_{rt}"> are *rotationally* aligned. This does not mean, that they are the same position, but only have the same orientation. We can ensure this alignment by having both forward vectors, of the real<img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+%5Cvec%7Br%7D" 
alt="\vec{r}"> and the virtual <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+%5Cvec%7Bv%7D" 
alt="\vec{v}"> target, pointing into the same direction.

![bodyWarp](uploads/picRotationalWorldWarping.PNG)

To get such an alignment, we have to rotate the virtual world by *d* degrees.\\
How much we can rotate the world depends on the user's head rotation. While the user moves his head we scale his head rotation, but we do not apply the rotation to his head transform, instead, we rotate the world correspondingly. 

1. Get the users head rotations per frame <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+r_%7Bframe%7D" 
alt="r_{frame}"> 
and per seconds <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+r_%7Bseconds%7D" 
alt="r_{seconds}">
 in degree. If the user's head rotations per second does not exceed a previously set *Head Rotation Trigger Threshold*, we stop here. This threshold can be freely adjusted in the Unity editor. On default we set it to 4° per second. This value worked well in our test scenarios.
2. Else, check, how much we still need to rotate the world:
    - Compute <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+d_%7Bneeded%7D" 
alt="d_{needed}">, the remaining angle between the virtual and the real target orientations.
    - The two objects are *rotationally* aligned, if <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+d_%7Bneeded%7D+%3D+0" 
alt="d_{needed} = 0">
3. Get the rotation scaling factor <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+r_%7Bscaled%7D" 
alt="r_{scaled}">: <br>
    Depending on the head rotation, we can scale the user's head rotation up or down:
    - Up: If we have to rotate the world into the same direction as the user's current head rotation.
    - Down: If the user's head rotation was not in the same direction as we have to rotate the world.
4. Get the angle, that we want to apply on the virtual world: <br>
   The difference between the rotation with the scaling and the initial rotation: <br>
        <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+r_%7Bangle%7D+%3D+r_%7Bscaled%7D+-+r_%7Bframe%7D" 
alt="r_{angle} = r_{scaled} - r_{frame}">
5. Get the final rotation, that we can apply to the virtual world: <br> Cases where <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+r_%7Bangle%7D" 
alt="r_{angle}"> is larger than <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+r_%7Bneeded%7D" 
alt="r_{needed}"> would lead to overturning the world. So, we have to check if <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+r_%7Bneeded%7D" 
alt="r_{needed}"> is smaller than <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+r_%7Bangle%7D" 
alt="r_{angle}"> with respect to the direction: <br> <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+r_%7Bworld%7D+%3D%0A++++++++++++%5Cbegin%7Bcases%7D%0A++++++++++++++max%28d_%7Bneeded%7D%2C+r_%7Bangle%7D%29%2C+%26+%5Ctext%7Bif%7D%5C+d_%7Bneeded%7D+%3C+0+%5C%5C%0A++++++++++++++min%28d_%7Bneeded%7D%2C+r_%7Bangle%7D%29%2C+%26+%5Ctext%7Botherwise%7D%0A++++++++++++%5Cend%7Bcases%7D" 
alt="r_{world} =
            \begin{cases}
              max(d_{needed}, r_{angle}), & \text{if}\ d_{needed} < 0 \\
              min(d_{needed}, r_{angle}), & \text{otherwise}
            \end{cases}">
6. Repeat.

WIP: Add Graphic

### Implementation

TODO

[Back to top](#world-warping)