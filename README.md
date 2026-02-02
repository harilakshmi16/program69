import math
a = float(input(&quot;Enter the first coefficient: &quot;))
b = float(input(&quot;Enter the second coefficient: &quot;))
c = float(input(&quot;Enter the third coefficient: &quot;))
if (a!=0.0):
d = (bb)-(4ac)
if (d==0.0):
print(&quot;The roots are real and equal.&quot;)
r = -b/(2a)
print(&quot;The roots are &quot;, r,&quot;and&quot;, r)
elif(d&gt;0.0):
print(&quot;The roots are real and distinct.&quot;)
r1 = (-b+(math.sqrt(d)))/(2a)
r2 = (-b-(math.sqrt(d)))/(2a)

print(&quot;The root1 is: &quot;, r1)
print(&quot;The root2 is: &quot;, r2)
else:
print(&quot;The roots are imaginary.&quot;)
rp = -b/(2a) ip = math.sqrt(-d)/(2a)
print(&quot;The root1 is: &quot;, rp, &quot;+ i&quot;,ip)
print(&quot;The root2 is: &quot;, rp, &quot;- i&quot;,ip)
else:
print(&quot;Not a quadratic equation.&quot;)
