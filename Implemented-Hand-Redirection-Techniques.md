# Which Redirection Techniques exist?
[![](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzViOWJiNTtcblxuJSVmbG93Y2hhcnRcbkFbSGFuZFJlZGlyZWN0b3JdIC0tPiBCW0JvZHlXYXJwaW5nXVxuQSAtLT4gQ1tXb3JsZFdhcnBpbmddXG5BIC0tPiBEW0ludGVycG9sYXRpb25dXG5cbkIgLS0-IEIxW0JvZHlXYXJwaW5nIEFwcHJvYWNoZXNdXG5DIC0tPiBDMVtXb3JsZFdhcnBpbmcgQXBwcm9hY2hlc11cbkQgLS0-IEQxW0ludGVycG9sYXRpb24gQXBwcm9hY2hlc11cblxuJSVTdHlsZVxuY2xhc3MgQSBjbGFzc0N1cnJlbnQ7IiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQiLCJ0aGVtZVZhcmlhYmxlcyI6eyJub2RlQm9yZGVyIjoiIzk0OTQ5MiIsIm5vZGVUZXh0Q29sb3IiOiIjMjc0MDU5In19LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzViOWJiNTtcblxuJSVmbG93Y2hhcnRcbkFbSGFuZFJlZGlyZWN0b3JdIC0tPiBCW0JvZHlXYXJwaW5nXVxuQSAtLT4gQ1tXb3JsZFdhcnBpbmddXG5BIC0tPiBEW0ludGVycG9sYXRpb25dXG5cbkIgLS0-IEIxW0JvZHlXYXJwaW5nIEFwcHJvYWNoZXNdXG5DIC0tPiBDMVtXb3JsZFdhcnBpbmcgQXBwcm9hY2hlc11cbkQgLS0-IEQxW0ludGVycG9sYXRpb24gQXBwcm9hY2hlc11cblxuJSVTdHlsZVxuY2xhc3MgQSBjbGFzc0N1cnJlbnQ7IiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQiLCJ0aGVtZVZhcmlhYmxlcyI6eyJub2RlQm9yZGVyIjoiIzk0OTQ5MiIsIm5vZGVUZXh0Q29sb3IiOiIjMjc0MDU5In19LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

There are three main conceptual approaches:

  1. [Body Warping](Body-Warping) - Manipulating the virtual hand movement by creating an offset between the virtual and the physical hand, such that both hands touch an object in their corresponding environments
  2. [World Warping](World-Warping) - Remapping a virtual object by rotating the virtual world around the user’s head
  3. Distortions of the complete virtual space or parts of it ([3D Interpolation](3D-Interpolation))- A discrepancy between the real and virtual hand movement 

# How to select a Redirection Technique in the toolkit?
We created a prefab for every *Redirection Technique*. They can be found at *Prefabs -> Redirection Techniques*. Simply drag and drop one prefab into the hierarchy. Now you can select it as:
- **Default Redirection Technique**:  Now you can select it as Redirection Technique in the *Redirection Manager* 
- **Only for one specific Redirected Prefab**:  Select it as Redirection Technique on the specific *Redirected Prefab*

## Create a new Redirection Technique?
There is a [Tutorial](Add-a-new-Redirection-Technique) that explains every step.
