[![Mermaidgraph Body Warping](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzljYzdjZTtcblxuJSVmbG93Y2hhcnRcbkFbSGFuZFJlZGlyZWN0b3JdIC0tPiBCW0JvZHlXYXJwaW5nXVxuQSAtLT4gQ1tXb3JsZFdhcnBpbmddXG5BIC0tPiBEW0ludGVycG9sYXRpb25dXG5cbkIgLS0-IEIxW0F6bWFuZGlhbiBldCBhbC5dXG5CIC0tPiBCMltDaGVuZyBldCBhbC5dXG5CIC0tPiBCM1tIYW4gZXQgYWwuXVxuQiAtLT4gQjRbWmVubmVyICYgS3LDvGdlcl1cblxuQyAtLT4gQzFbV29ybGRXYXJwaW5nIEFwcHJvYWNoZXNdXG5EIC0tPiBEMVtJbnRlcnBvbGF0aW9uIEFwcHJvYWNoZXNdXG5cbiUlU3R5bGVcbmNsYXNzIEIgY2xhc3NDdXJyZW50O1xuIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQiLCJ0aGVtZVZhcmlhYmxlcyI6eyJub2RlQm9yZGVyIjoiIzk0OTQ5MiIsIm5vZGVUZXh0Q29sb3IiOiIjMjc0MDU5In19LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzljYzdjZTtcblxuJSVmbG93Y2hhcnRcbkFbSGFuZFJlZGlyZWN0b3JdIC0tPiBCW0JvZHlXYXJwaW5nXVxuQSAtLT4gQ1tXb3JsZFdhcnBpbmddXG5BIC0tPiBEW0ludGVycG9sYXRpb25dXG5cbkIgLS0-IEIxW0F6bWFuZGlhbiBldCBhbC5dXG5CIC0tPiBCMltDaGVuZyBldCBhbC5dXG5CIC0tPiBCM1tIYW4gZXQgYWwuXVxuQiAtLT4gQjRbWmVubmVyICYgS3LDvGdlcl1cblxuQyAtLT4gQzFbV29ybGRXYXJwaW5nIEFwcHJvYWNoZXNdXG5EIC0tPiBEMVtJbnRlcnBvbGF0aW9uIEFwcHJvYWNoZXNdXG5cbiUlU3R5bGVcbmNsYXNzIEIgY2xhc3NDdXJyZW50O1xuIiwibWVybWFpZCI6eyJ0aGVtZSI6ImRlZmF1bHQiLCJ0aGVtZVZhcmlhYmxlcyI6eyJub2RlQm9yZGVyIjoiIzk0OTQ5MiIsIm5vZGVUZXh0Q29sb3IiOiIjMjc0MDU5In19LCJ1cGRhdGVFZGl0b3IiOmZhbHNlfQ)

### Introduction

TODO

##### Implementations
In our toolkit, we implemented various approaches:

- [Azmandian et al.](#azmandian-et-al)
- [Cheng et al.](#cheng-et-al)
- [Han et al.](#han-et-al)
- [Zenner & Krüger](#zenner-and-krüger)

## Azmandian et al. 
[![Mermaidgraph Body Warping Azmandian et al.](https://mermaid.ink/img/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzljYzdjZTtcblxuJSVmbG93Y2hhcnRcbkJbLi4uXSAtLT5cbkNbQm9keSBXYXJwaW5nXVxuXG5DIC0tPiBDMVtBem1hbmRpYW4gZXQgYWwuXVxuQyAtLT4gQzJbQ2hlbmcgZXQgYWwuXVxuQyAtLT4gQzNbSGFuIGV0IGFsLl1cbkMgLS0-IEM0W1plbm5lciAmIEtyw7xnZXJdXG5cbiUlU3R5bGVcbmNsYXNzIEMxIGNsYXNzQ3VycmVudDtcbiIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0IiwidGhlbWVWYXJpYWJsZXMiOnsibm9kZUJvcmRlciI6IiM5NDk0OTIiLCJub2RlVGV4dENvbG9yIjoiIzI3NDA1OSJ9fSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)](https://mermaid-js.github.io/mermaid-live-editor/#/edit/eyJjb2RlIjoiZ3JhcGggVERcblxuJSVjbGFzc0RlZlxuY2xhc3NEZWYgY2xhc3NDdXJyZW50IGZpbGw6IzljYzdjZTtcblxuJSVmbG93Y2hhcnRcbkJbLi4uXSAtLT5cbkNbQm9keSBXYXJwaW5nXVxuXG5DIC0tPiBDMVtBem1hbmRpYW4gZXQgYWwuXVxuQyAtLT4gQzJbQ2hlbmcgZXQgYWwuXVxuQyAtLT4gQzNbSGFuIGV0IGFsLl1cbkMgLS0-IEM0W1plbm5lciAmIEtyw7xnZXJdXG5cbiUlU3R5bGVcbmNsYXNzIEMxIGNsYXNzQ3VycmVudDtcbiIsIm1lcm1haWQiOnsidGhlbWUiOiJkZWZhdWx0IiwidGhlbWVWYXJpYWJsZXMiOnsibm9kZUJvcmRlciI6IiM5NDk0OTIiLCJub2RlVGV4dENvbG9yIjoiIzI3NDA1OSJ9fSwidXBkYXRlRWRpdG9yIjpmYWxzZX0)

To define an incremental warp that will be applied to the virtual hand, Azmandian et al. first measured the distance vector *T* between the virtual target *W_V* and the real target *W\_T*:

![formula](https://render.githubusercontent.com/render/math?math=T=W_V-W_T)

The position $P_H$ of the user's physical hand is measured when body warping is activated. Azmandian et al. defined it as the warping origin *W_O*. With this, they computed the warping ratio as followed:
  
![formula](https://render.githubusercontent.com/render/math?math=\alpha=max(0,min(1,\frac{(W_T-W_O)*(P_H-W_O)}{(W_T-W_O)^2})))

The final warp results from *w = T \* α*. To compute the final virtual hand position this warp gets applied to the hand position of the physical hand:*$P_H + w*

**Note:**
*We fixed a typo in the formula depicted in the original paper by switching min and max.*

##### Implementation

The implementation can be found in *_scripts/Redirection/RedirectionTechniques/BodyWarping/Azmandian_BodyWarping.cs*

```csharp 
public override void Init(RedirectedPrefab redirectedPrefab, Transform head)
        {
            _t = redirectedPrefab.GetVirtualTargetPos() - redirectedPrefab.GetRealTargetPos();
        }


public override void ApplyRedirection(Transform realHandPos, Transform virtualHandPos, Transform warpOrigin, RedirectedPrefab target,
            Transform bodyTransform)
        {
            // set pH to users hand position
            pH = realHandPos.position;
            // define warping origin
            w0 = warpOrigin.position;
            // define the warping end
            wT = target.GetRealTargetPos();
            // compute the warping ratio
            a = Mathf.Max(0, Mathf.Min(1, (Vector3.Dot((wT - w0), (pH - w0))) / Vector3.Dot(wT - w0, wT - w0)));
            // compute the new position
            var w = a * _t;
            // apply the warp to the virtual hand
            virtualHandPos.position = realHandPos.position + w;
        }
```



**More information:** <br>
Mahdi Azmandian et al., Haptic Retargeting: Dynamic Repurposing of Passive Haptics for Enhanced Virtual Reality Experiences. <br>
In Proceedings of the 2016 CHI Conference on Human Factors in Computing Systems (CHI ’16). ACM, New York, NY, USA, 1968–1979. <br>
DOI: [10.1145/2858036.2858226](https://dl.acm.org/doi/10.1145/2858036.2858226)

[Back to top](Body-Warping) 