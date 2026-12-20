# Daily NumPy Practice with ChatGPT, Claude. Meta AI (WhatsApp) 20th December 2026

<b>NumPy Revision — Set 2/50</b>

<b>Focus:</b> Strengthening fundamentals and testing whether you can apply them independently.

<b>Exercise 1 — Array creation and properties</b>

Create a NumPy array representing rainfall measurements for 12 months:

<code>[120, 135, 98, 75, 60, 45, 30, 40, 65, 110, 150, 140]</code>

Write Python code to:

<ul>
  <li>Create the NumPy array.</li>
  <li>Display its shape.</li>
  <li>Display its number of dimensions.</li>
  <li>Display its total number of elements.</li>
  <li>Calculate the mean rainfall.</li>
  <li>Find the month with the maximum rainfall (use its array index).</li>
</ul>

# NumPy Script & Solution of Exercise 01/10

```Python
import numpy as np

a = np.array([120, 135, 98, 75, 60, 45, 30, 40, 65, 110, 150, 140])

print(a) # prints the array
print(a.shape) # shows (12,) as there are only 12 elements
print(a.ndim) # shows only 1 dimension
print(a.size) # shows that there are total 12 elements
print(a.mean()) # shows 89.0 is the average
print(a.max()) # 150 is the maximum therefore November would the month which would be considered with the highest reading of rainfall
```
```Python
[120 135  98  75  60  45  30  40  65 110 150 140]
(12,)
1
12
89.0
150
```

<b>Exercise 2 — Indexing and slicing</b>

Given this array:

```Python
ndvi = np.array([
    [0.21, 0.35, 0.42, 0.51],
    [0.18, 0.29, 0.63, 0.72],
    [0.45, 0.56, 0.68, 0.81],
    [0.12, 0.31, 0.49, 0.59]
])
```

Write code to:
<ul>
  <li>Extract the value <code>0.63</code>.</li>
  <li>Extract the entire third row.</li>
  <li>Extract the entire second column.</li>
  <li>Extract the first two rows.</li>
  <li>Extract the last two columns.</li>
</ul>

# NumPy Script & Solution of Exercise 02/10

```Python
import numpy as np

ndvi = np.array([
    [0.21, 0.35, 0.42, 0.51],
    [0.18, 0.29, 0.63, 0.72],
    [0.45, 0.56, 0.68, 0.81],
    [0.12, 0.31, 0.49, 0.59]
])

a = ndvi[1,2]
b = ndvi[2]
c = ndvi[:,1]
d = ndvi[0:2,:]
e = ndvi[:,2:4]

print(a)
print(b)
print(c)
print(d)
print(e)
```
```Python
0.63
[0.45 0.56 0.68 0.81]
[0.35 0.29 0.56 0.31]
[[0.21 0.35 0.42 0.51]
 [0.18 0.29 0.63 0.72]]
[[0.42 0.51]
 [0.63 0.72]
 [0.68 0.81]
 [0.49 0.59]]
```
