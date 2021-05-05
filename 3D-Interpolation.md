# Introduction

In contrast to the other approaches, where a virtual target gets mapped to a real target by using a real and a virtual position, the interpolation approach is about creating many small offset points in space and interpolating between them. This can be used, for example, to map a deformed virtual surface onto a differently shaped physical surface. When a user moves the virtual hand over the virtual object surface, the user simultaneously touches the real surface with the real hand. 

To make this work smoothly, different offset points are set in the Unity editor. For example, for a cube with different shapes, these could be all the corner points. Now the hand is interpolated while moving along the points or edges. An example is shown below.

![Interpolation Example](uploads/Interpolation.PNG)
Both picture show the same redirection scenario - a white physical cube is mapped to a virtual larger rectangle cube, indicated as yellow. In this scenario, eight offsets are defined, each for one corner of the cubes. On the top picture (a) the virtual hand touches the bottom left corner of the virtual cube and the real hand the same corner on the physical cube. When the hand now moves along the front edge of both cubes, the hand will reach the right corner of each cube simultaneously (b).

To interpolate between these offsets, various interpolation methods can be used. In the toolkit we have implemented the Inverse Distance Weighting algorithm so far.

## Inverse Distance Weighing (IDW)

The IDW is an interpolation method based on the principle of spatial correlation, i.e. things that are closer together are also more similar in value. The algorithm uses only the distance between the individual measurement points and the point to be calculated as the influencing factor for the interpolation, i.e. the greater the distance, the smaller the influence of the measurement point.  The weighting is therefore inversely proportional to the distance. For all real hand positions we can compute the corresponding virtual hand position as following:

<img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+%5Cbegin%7Bequation%7D%0A+++++++++++++u%28x%29+%3D%0A++++++++++++%5Cbegin%7Bcases%7D%0A++++++++++++++%5Cdfrac%7B%5Csum_%7Bi%3D1%7D%5E%7BN%7Dw_i%28x%29u_i%7D+%7B%5Csum_%7Bi%3D1%7D%5E%7BN%7Dw_i%28x%29%7D%5C+%2C+%26+%5Ctext%7Bif%7D%5C+d%28x%2Cx_i%29+%5Cneq+0+%5Ctext%7B+for+all+%7D+i%5C%5C%0A++++++++++++++u_i+%5C%2C+%26+%5Ctext%7Bif%7D%5C+d%28x%2Cx_i%29+%3D+0+%5Ctext%7B+for+some+%7D+i%0A++++++++++++%5Cend%7Bcases%7D%0A++++++++%5Cend%7Bequation%7D+++%0A" 
alt="\begin{equation}
             u(x) =
            \begin{cases}
              \dfrac{\sum_{i=1}^{N}w_i(x)u_i} {\sum_{i=1}^{N}w_i(x)}\ , & \text{if}\ d(x,x_i) \neq 0 \text{ for all } i\\
              u_i \, & \text{if}\ d(x,x_i) = 0 \text{ for some } i
            \end{cases}
        \end{equation}   
">

Where

<img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+%5Cbegin%7Bequation%7D%0A++++w_i%28x%29+%3D+%5Cdfrac%7B1%7D%7Bd%28x%2Cx_i%29%5Ep%7D%0A%5Cend%7Bequation%7D" 
alt="\begin{equation}
    w_i(x) = \dfrac{1}{d(x,x_i)^p}
\end{equation}">

<img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+u%28x%29" 
alt="u(x)"> is the virtual hand position at the real hand position <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+x"
alt="x"> and
<img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+d" 
alt="d">,
a given distance function from <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+x_i"
alt="x_i">
to <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+x" 
alt="x">. <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+N" 
alt="N"> is the total amount of points and <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+p" 
alt="p"> is a positive real number, called the power parameter. It influences the weighting of the distance, the higher <img src=
"https://render.githubusercontent.com/render/math?math=%5Cdisplaystyle+p" 
alt="p"> is, the more account is taken of the principle that what lies further away is more dissimilar than what lies close.

### Implementation

The implementation can be found in `_scripts/Redirection/RedirectionTechniques/Interpolation/InverseDistanceWeighting.cs`

```csharp 
public override void ApplyRedirection(Transform realHandPos, Transform virtualHandPos, Transform warpOrigin, RedirectionObject target,
            Transform bodyTransform)
        {
            virtualHandPos.position = IDW(realHandPos.position, target);
        }

    private Vector3 IDW(Vector3 x, RedirectionObject target)
        {
            var u = Vector3.zero;
            var points = target.GetAllPositions();

            var topSum = Vector3.zero;
            var bottomSum = 0f;
            
            foreach (var point in points)
            {
                var d = Vector3.Distance(x, point.GetRealPosition());
                if (d == 0f)
                {
                    return x + point.GetVirtualPosition() - point.GetRealPosition();
                }
                var w = Mathf.Pow(1 / d, p);
                
                
                topSum += w * (point.GetVirtualPosition() - point.GetRealPosition());
                bottomSum += w;
                
            }

            u = topSum / bottomSum;
            return x + u;
        }
```