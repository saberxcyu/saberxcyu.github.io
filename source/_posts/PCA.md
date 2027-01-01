---
title: Principal Component Analysis
date: 2026-12-31
mathjax: true
categories: [blog]
tags: [machine learning]
---

Given a data matrix $X \in \mathbb{R}^{m \times n}$, where each of the $m$ rows captures an observation and each of the $n$ columns stands for an attribute, PCA (Principal Component Analysis) allows us to represent this data in a lower-dimensional linear subspace. 

Today, with AI, PCA can be implemented in just a few seconds. Simply understanding what it does is not enough, so in this blog, in addition to its working principles, we will also cover some intuitive ways to understand this technique, and explore a few use cases where applying PCA might or might not be a good idea.

## What is PCA?

At its very core, PCA is a tool for encoding data. It finds the directions along which our $n$-dimensional data have the greatest variance and subsequently performs a change of basis into those directions. Someone proved that solving for these directions is equivalent to finding the eigenvectors of the covariance matrix of $X$. 

So perhaps the most straightforward way to perform PCA is to first construct the covariance matrix, denoted by $R_x$ below.

$$
R_x = \mathbb{E}\left[(\mathbf{x} - \boldsymbol{\mu})(\mathbf{x} - \boldsymbol{\mu})^T\right]
$$

where $\boldsymbol{\mu}$ is the mean of the underlying distribution.

Empirically, this expectation can be estimated using Monte Carlo:

$$
\hat{R}_x = \frac{1}{m} X_c^T X_c
$$

where $X_c$ is the mean-centered version of $X$, obtained by subtracting the sample mean of each column from its corresponding entries.

The resulting $\hat{R}_x$ will look something like this:

  <figure>
    <img src="covariance_matrix.png" alt="covariance_matrix" style="width:432px; max-width:100%; display:block; margin:auto;">
    <figcaption style="text-align:center; font-size:0.85em; color:#888;">
      Figure 1: A demonstration of the covariance matrix.
    </figcaption>
  </figure>

where the diagonal entries capture the variances along each direction, and the off-diagonal elements capture the covariances. 

Since this matrix is square and symmetric, we can find its eigenvectors directly by applying eigendecomposition.

Recall the definition of the eigenvalues ($\lambda$) and eigenvectors ($\mathbf{v}$) of a matrix $A$:

$$
A\mathbf{v} = \lambda\mathbf{v}
$$

Here, an eigenvector $\mathbf{v}$ represents a special direction along which applying the linear transformation matrix $A$ simply scales it instead of rotating it. And $\lambda$, the eigenvalue, in this case is the scaling factor.

So, how do we find these special directions? The simplest way to do this is to rearrange the equation and then solve for zero determinant:

$$
(A - \lambda I)\mathbf{v} = 0
$$

$$
\det(A - \lambda I) = 0
$$

> **A quick note on eigendecomposition:** in practice, there are quicker ways to solve for the eigenvalues and eigenvectors than relying on the determinant (e.g., QR decomposition, Singular Value Decomposition), but the idea under the hood is the same.

After performing eigendecomposition, we will obtain 3 different matrices from $\hat{R}_x$:

$$
\hat{R}_x = V\Lambda V^T
$$

The eigenvectors we are looking for are stored as columns in $V$. 

The corresponding eigenvalues are stored along the diagonal of $\Lambda$ (this symbol is capital "lambda"), and they describe how much variance there is in the direction along each corresponding eigenvector. 

By sorting the eigenvalues and eigenvectors in descending order and keeping only the first $k$ sets of them, we obtain a $k$-dimensional subspace which we can use to represent the original data $X$ (ideally, $k \ll n$).

To encode the data into this subspace, we simply compute

$$
Z = X_c V_k
$$

where $Z \in \mathbb{R}^{m \times k}$ is the representation matrix.

And that's pretty much it for how PCA works.

## Two Ways to Think About PCA Intuitively

Throughout my journey, I've come across two intuitive ways to think about PCA. I hope these can help you better understand the method as well.

1) **Geometrically**, imagine plotting a candidate line through the origin to represent a potential PCA direction. Next, we find the orthogonal distances from our data points to this line. We will square the distance before taking their sum or average and then find the candidate with minimum squared distance (equivalent to finding maximum variance). 

   Afterwards, we rotate the axes of the coordinate system into those directions. The same data are now expressed with these new axes. 

   This is something I learned from my MSc supervisor, Dr. Rong Zheng.

   <figure>
     <img src="geometric_pca.gif" alt="geometric_pca" style="width:448px; max-width:100%; display:block; margin:auto;">
     <figcaption style="text-align:center; font-size:0.85em; color:#888;">
       Figure 2: A geometric understanding of Principal Component Analysis.
     </figcaption>
   </figure>

2) **Algebraically**, think of PCA being achieved by decorrelating the covariances (the off-diagonal elements) in the covariance matrix $R_x$. After performing the change of basis, we will be left with a covariance matrix of $Z$ where the off-diagonal entries are all zeroes (equivalent to $\Lambda$ actually).

   <figure>
     <img src="algebraic_pca.gif" alt="algebraic_pca" style="width:448px; max-width:100%; display:block; margin:auto;">
     <figcaption style="text-align:center; font-size:0.85em; color:#888;">
       Figure 3: An algebraic understanding of Principal Component Analysis.
     </figcaption>
   </figure>

## When is PCA useful?

Now that we have some basic understanding of the method, let's explore a few situations where applying PCA makes sense, and maybe more interestingly, where it doesn't.

First, consider the three sets of data below. 

Step 1 is going to be mean-centering the data. Afterwards, we will find the directions with maximum variances and then drop the secondary axis. This allows us to represent the data with just one dimension.

  <figure>
    <img src="example1-3.gif" alt="example1-3" style="width:100%; max-width:820px; display:block; margin:auto;">
    <figcaption style="text-align:center; font-size:0.85em; color:#888;">
      Figure 4: Example 1 (positive covariance), 2 (zero covariance), and 3 (negative covariance).
    </figcaption>
  </figure>

In this operation, do you see a problem with Example 2? 

PCA doesn't really help in this case, and dropping an axis to reduce the dimension would probably be a disaster since the representation contains so much error (the red dotted lines in the visual). 

Also, if we think about this from the algebraic perspective above, it kinda becomes obvious that PCA won't work well in this case because the data contain no covariances, so there isn't really anything to do PCA on. 

> **Application:** A real application to Example 1 (positive covariance) could be house size ($x_1$) vs. the number of bedrooms ($x_2$), and perhaps you are using this data to predict house prices. For Example 2 (zero covariance), it could be that you are trying to predict shipping costs, using shipping distance ($x_1$) vs. package weight ($x_2$). Finally, Example 3 (negative covariance) could be predicting how likely someone is to replace their phone, given $x_1$ how long they've used it, and $x_2$ the remaining battery life.

OK. What about these three cases below?

  <figure>
    <img src="example4-6.gif" alt="example4-6" style="width:100%; max-width:820px; display:block; margin:auto;">
    <figcaption style="text-align:center; font-size:0.85em; color:#888;">
      Figure 5: Example 4 ($y$ = $x^2$ + 1.5$x$), 5 ($y$ = $x^2$), and 6 ($y$ = $x^2$ - 1.5$x$), within a pre-determined range of [$-x$, $x$], where $y$ represents the vertical axis ($x_2$).
    </figcaption>
  </figure>

Again, the middle one looks problematic since the parabola also has no covariance. 

Using PCA to reduce the dimensionality in this case is a bad call. In fact, we all know there is a better way to do this. 

Since the data follows the parabola of $y$ = $x^2$, $x_2$ is just $x_1$ squared, so even if we drop the second dimension, we can always reconstruct it using $x_1^2$. 

Just that it is a non-linear relationship that PCA doesn't capture here. It is kinda like bending the remaining axis into a curve, as shown below. And it is amazing because the reconstruction in this case would be completely error-free.

  <figure>
    <img src="nonlinear_axis.gif" alt="nonlinear_axis" style="width:41%; max-width:338px; display:block; margin:auto;">
    <figcaption style="text-align:center; font-size:0.85em; color:#888;">
      Figure 6: Example 5 ($y$ = $x^2$) with non-linear representation.
    </figcaption>
  </figure>

> **Application:** Interestingly, we can illustrate all three examples using one application. Let's say $x_1$ is driving speed (km/h), and $x_2$ is fuel consumption (l/km). And perhaps you are trying to predict something like the CO2 emission of a car with these features. Here, we have a special case because fuel consumption reaches an optimum when we drive around 80-90 km/h. Let's say we are driving in the city and our speed drops below that range, it is likely that we need to hit the gas and brake more often, so fuel consumption rises. And when we take it to the highway and go beyond this range, aerodynamics can get pretty bad too. So Example 4 here could be the same kind of data collected from highway-only driving (speed > 90 km/h, with positive covariance), whereas Example 5 could be a mixture of both city and highway (zero covariance), and Example 6 would be city-driving only (speed < 80 km/h, negative covariance).

Alright. Now, what if we look at Example 5 above, but this time in an even higher dimension?

  <figure>
    <img src="example7.gif" alt="example7" style="width:41%; max-width:338px; display:block; margin:auto;">
    <figcaption style="text-align:center; font-size:0.85em; color:#888;">
      Figure 7: Example 7 ($y$ = $x_1^2$ + $x_2^2$), where $y$ represents the vertical axis ($x_3$). This is the 3D version of Example 5 above.
    </figcaption>
  </figure>


The 3D visual is a little bit messier, but the underlying idea is exactly the same. Regardless of whether we are projecting from 2D to 1D, or from 3D to 2D (or directly to 1D), using PCA here doesn't make a whole lot of sense because the reconstruction error is too large.

How about this one, where the data points form a cross?

  <figure>
    <img src="example8.gif" alt="example8" style="width:41%; max-width:338px; display:block; margin:auto;">
    <figcaption style="text-align:center; font-size:0.85em; color:#888;">
      Figure 8: Example 8 with data points sitting along the two axes.
    </figcaption>
  </figure>

As we can see, once we discard the second principal direction, the data points that extend along that direction are very poorly represented. In fact, several points that were originally quite far apart can end up being projected onto almost the same location.

So using PCA here is also a bad idea. 

Actually, if the data points are sitting along the two axes like that, it kinda indicates that they are inherently 2D, so we will be better off representing them with 2 axes. Even with a non-linear representation method (like an autoencoder), it is still not likely that we can reduce its dimension to 1.

## A Few Closing Thoughts

One thing I hope these examples illustrate is that the usefulness of PCA depends heavily on the underlying structure of the data, as well as what we intend to do with it.

PCA is exceptionally good at what it is designed to do. Given a fixed number of dimensions, it finds the linear subspace that preserves the most variance in the data.

But whether this works well for our data is an entirely different question. And perhaps this is the question we should be asking ourselves before applying PCA.

Alright, that's it for this blog. I've run out of examples. 😆

I hope you enjoyed these perspectives on PCA.

Happy New Year too, by the way! Alright, I'd better go be with my family now.

2026-12-31
