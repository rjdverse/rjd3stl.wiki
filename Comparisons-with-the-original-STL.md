### Comparison with the original (FORTRAN) algorithm

#### Example 1

```R
# original stl
s<-rjd3toolkit::ABS$X0.2.09.10.M
r1<-stl(s, s.window = 11, s.degree = 0, t.window=23, t.degree = 1, l.window=13, l.degree=1, s.jump=1, t.jump=1, l.jump=5, inner=2, outer=25)
t1<-r1$time.series[,'trend']

# jd3 stl
r2<-rjd3stl::stlplus(s, 12, multiplicative = FALSE, swindow=11, twindow = 23, lwindow = 13, sdegree = 0, tdegree = 1, ldegree = 1, sjump = 0, tjump=0, ljump=4, ninnerloop = 2, nouterloop = 25, legacy = FALSE)
t2<-r2$decomposition[,'t']

# comparison
print(summary(t1-t2))

# output
#      Min.    1st Qu.     Median       Mean    3rd Qu.       Max. 
# -1.000e-11 -2.274e-13  0.000e+00  4.039e-13  2.274e-13  3.934e-11 
```

#### Example 2

```R
# original stl
s<-rjd3toolkit::ABS$X0.2.09.10.M
r1<-stl(s, s.window = 11, s.degree = 0, t.window=23, t.degree = 1, l.window=13, l.degree=1, s.jump=1, t.jump=1, l.jump=5, inner=2, outer=25)
t1<-r1$time.series[,'trend']

# jd3 stl
r2<-rjd3stl::stlplus(s, 12, multiplicative = FALSE, swindow=11, twindow = 23, lwindow = 13, sdegree = 0, tdegree = 1, ldegree = 1, sjump = 0, tjump=0, ljump=4, ninnerloop = 2, nouterloop = 25, legacy = FALSE)
t2<-r2$decomposition[,'t']

# comparison
print(summary(t1-t2))

# output
#      Min.    1st Qu.     Median       Mean    3rd Qu.       Max. 
# -1.000e-11 -2.274e-13  0.000e+00  4.039e-13  2.274e-13  3.934e-11 
```
#### Example 3

```R
univariate_ts<-function(s){
  return (ts(frequency = frequency(s), start=start(s), data=as.numeric(s)))
}

# original stl
s<-rjd3toolkit::retail$BookStores
r1<-stl(univariate_ts(s), s.window = 11, t.window=23, l.window=13, inner=2, outer=10)
t1<-r1$time.series[,'trend']

# default jumps
sjump=ceiling(.1*11)-1
tjump=ceiling(.1*23)-1
ljump=ceiling(.1*13)-1

# jd3 stl
r2<-rjd3stl::stlplus(s, 12, multiplicative = FALSE, swindow=11, twindow = 23, lwindow = 13, tjump = tjump, sjump = sjump, ljump=ljump, ninnerloop = 2, nouterloop = 10, legacy = FALSE)
t2<-r2$decomposition[,'t']

print(length(s))

# comparison
print(summary(t1-t2))

# jd3 stl
r3<-rjd3stl::stlplus(s, 12, multiplicative = FALSE, swindow=11, twindow = 23, lwindow = 13, tjump = tjump, sjump = sjump, ljump=ljump, ninnerloop = 2, nouterloop = 10, legacy = TRUE)
t3<-r3$decomposition[,'t']

# comparison
print(summary(t1-t3))

# output
#      Min.    1st Qu.     Median       Mean    3rd Qu.       Max. 
#   -0.25663   -0.02618   0.03029    0.05054    0.07625    0.46717  
#  -3.638e-12 -2.274e-13  0.000e+00  2.159e-13  4.547e-13  1.114e-11
```

#### Main differences

- The jumps are 0-based in rjd3stl: 0 jump means no jump. The corresponding value in stl is 1 
- By defaut, jd3 consider multiplicative decompositions (not available in R)
- Use in jd3 the option 'legacy = TRUE' to reproduce the bug of R in the computation of the median (bug that appears in 10% of the cases, only in series with an even number of data)  

