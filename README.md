# Customer Segmentation With K-Means

I did not want all of my pinned projects to be classification problems, so I turned the clustering work into a separate repo. The idea here was to group customers into segments and make the cluster choice less arbitrary by checking silhouette score across multiple values of `k`.

## Dataset

- Source: `cust_segmentation_public.csv`
- Local copy included in `data/cust_segmentation_public.csv`
- Rows used: `850`
- Numeric features used for clustering: `Age`, `Edu`, `Years Employed`, `Income`, `Card Debt`, `Other Debt`, `Defaulted`, `DebtIncomeRatio`

## What I tried

- scaled the numeric features before clustering
- tested cluster counts from `k=2` to `k=6`
- compared inertia and silhouette score
- picked the best `k` from the silhouette score in this run
- used PCA to visualize clusters in 2D
- created a heatmap of cluster mean profiles to make the segments easier to interpret

## Best result

The best silhouette score in this run was at **k = 4**.

- Best `k`: `4`
- Silhouette score: `0.2012`
- Cluster sizes: `211`, `275`, `281`, `83`

This is not a huge silhouette score, so I would describe the separation as usable but not super clean. That is actually why I like this as a student project: it shows the result honestly instead of pretending the clustering is perfect.

## Plots

### Picking the cluster count
![K selection](images/k_selection.png)

### PCA cluster scatter
![Cluster scatter](images/cluster_scatter_pca.png)

### Cluster profile heatmap
![Cluster heatmap](images/cluster_profile_heatmap.png)

## What worked

- checking multiple values of `k` made the cluster choice easier to defend
- PCA helped the clusters feel more visual and easier to explain
- the profile heatmap made the segments more useful than just showing label numbers

## What did not work so well

- cluster separation is only moderate, so this should be treated as exploratory segmentation
- interpretation would be stronger with more business context about the customers

## What I would improve next

- test Gaussian Mixture Models or hierarchical clustering
- engineer better customer behavior features
- write short segment names based on the profile table

## Files

- Notebook: `customer_segmentation_kmeans.ipynb`
- Cluster search summary: `results/k_search.csv`
- Cluster profiles: `results/cluster_profile.csv`
- Saved summary: `results/metrics.json`

## Run

```bash
pip install -r requirements.txt
```

Then open the notebook and run the cells top to bottom.
