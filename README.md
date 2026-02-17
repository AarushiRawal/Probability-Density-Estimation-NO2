# Probability Density Function Learning using NO₂ Data

## Project Overview

This project applies a roll-number-based non-linear transformation to NO₂ air quality data and estimates the parameters of a Gaussian-type probability density function.

The objectives of this project are:

- Transform raw NO₂ values using a custom non-linear function  
- Estimate parameters of a probability density model  
- Visualize both empirical distribution and fitted PDF  

---

## Non-Linear Transformation

Each NO₂ value `x` is transformed into `z` using:

z = x + a_r sin(b_r x)

Where:

- a_r = 0.05 × (r mod 7)  
- b_r = 0.3 × (r mod 5 + 1)  
- r = University Roll Number  

This introduces controlled non-linearity based on the roll number.

---

## Probability Density Model

We estimate parameters of the function:

p̂(z) = c · exp(-λ (z - μ)²)

Estimated parameters:

- μ (Mean)
- λ (Precision parameter)
- c (Normalization constant)

Using statistical relationships:

λ = 1 / (2σ²)  
c = √(λ / π)

---

# Visualizations

## Histogram of Transformed Data

![Histogram](histogram_z.png)

This histogram shows the empirical distribution of transformed values `z`.

---

## Fitted Probability Density Function

![Fitted PDF](fitted_pdf.png)

The curve represents the learned probability density function:

p̂(z) = c · exp(-λ (z - μ)²)

The fitted curve closely follows the distribution of the transformed data.

---

# Dependencies

- pandas  
- numpy  
- matplotlib  

---

# Key Learning Outcomes

- Non-linear feature transformation  
- Parameter estimation using mean and variance  
- Relationship between variance and precision  
- Visualization of probability density functions  
- Practical implementation using Python  
