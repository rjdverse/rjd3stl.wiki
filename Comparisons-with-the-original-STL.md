### Comparison with the original (FORTRAN) algorithm

#### Example 1

```R
# original stl
s<-rjd3toolkit::ABS$X0.2.09.10.M
r1<-stl(s, s.window = 7, s.degree = 0, t.window=23, t.degree = 1, l.window=13, l.degree=1, s.jump=1, t.jump=1, l.jump=2, inner=2, outer=3)
t1<-r1$time.series[,'trend']

# jd3 stl
r2<-rjd3stl::stlplus(s, 12, multiplicative = FALSE, swindow=7, twindow = 23, lwindow = 13, sjump = 0, tjump=0, ljump=1, ninnerloop = 2, nouterloop = 3, legacy = TRUE)
t2<-r2$decomposition[,'t']

# comparison
print(summary(t1-t2))

# output
#      Min.    1st Qu.     Median       Mean    3rd Qu.       Max. 
# -3.979e-11 -3.411e-13  0.000e+00 -9.603e-14  2.274e-13  2.206e-11 
```

#### Example 2

```R
# original stl
s<-rjd3toolkit::ABS$X0.2.09.10.M
r1<-stl(s, s.window = 11, s.degree = 0, t.window=23, t.degree = 1, l.window=13, l.degree=1, s.jump=1, t.jump=1, l.jump=5, inner=2, outer=15)
t1<-r1$time.series[,'trend']

# jd3 stl
r2<-rjd3stl::stlplus(s, 12, multiplicative = FALSE, swindow=11, twindow = 23, lwindow = 13, sjump = 0, tjump=0, ljump=4, ninnerloop = 2, nouterloop = 15, legacy = TRUE)
t2<-r2$decomposition[,'t']

# comparison
print(summary(t1-t2))

# output
#      Min.    1st Qu.     Median       Mean    3rd Qu.       Max. 
# -1.955e-11 -3.411e-13  0.000e+00  1.668e-13  3.411e-13  3.820e-11 
```

#### Main differences

- The jumps are 0-based in rjd3stl: 0 jump means no jump. The corresponding value in stl is 1 
- By defaut, jd3 consider multiplicative decompositions (not available in R)
- Use in jd3 the option 'legacy = TRUE' to reproduce the bug of R in the computation of the median (bug that appears in 10% of the cases)  

