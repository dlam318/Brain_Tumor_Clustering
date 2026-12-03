# Brain_Tumor_Clustering
Using machine learning models(K-means, K-means++, and encoder + K-means++) to cluster tumors
Dylan Lam and Madison Humeston
University of California, Riverside
dlam079@ucr.edu and mhume004@ucr.edu

Title: MRI Segmentation Based on Kaggle Brain Tumor Scans: Using K-Mean Clustering and
Filters
Motivation: MRI Segmentation processes MRIs into distinct regions to increase automation and
efficiency of slice by slice tracing. With an algorithm specializing in segmentation it can
accurately diagnose diseases and can quantify the volume of the component accurately. This
data can in turn help doctors make diagnostics and plan for treatment.
What You Hope to Do: This project falls under the unsupervised clustering category. We will
use Kaggle’s brain tumor scans to train an algorithm to segment MRI scans into healthy tissues
and tumors. By applying k-mean clustering and filters, we aim to train the algorithm to accurately
identify regions of the brain and classify them. The analysis will include the k-mean elbow curve
and segmentation accuracy. We also intend to see if it can point out abnormalities in scans to
streamline the diagnostic stage. The expected outcome is a better understanding of how
algorithms are used in the medical field to streamline the diagnostic stage additionally how
algorithms fall short in detecting diseases.

Proposal: MRI Segmentation processes MRIs into distinct regions to increase
automation and efficiency of slice by slice tracing. With an algorithm specializing in segmentation it can accurately diagnose diseases and can quantify the volume of the component
accurately. This data can in turn help doctors make diagnostics and plan for treatment. This
is shown in ”Brain Tumor Detection and Prediction in MRI Images Utilizing a Fine-Tuned
Transfer Learning Model Integrated Within Deep Learning Frameworks” research from National Library of Medicine5
. Additionally ”Automated Brain Tumor Identification in MRI
Scans Using State-of-the-Art Deep Learning Models” from IEEE 6 deals with using machine
learning to identify tumors in MRI scans. The potential of machine learning in detecting
tumors in MRI’s scans is great.
2. Rationale: The Kaggle Brain Tumor MRI dataset is very well suited for our objectives.
It covers the top three most common tumor types, glioma, meningioma, and pituitary. It
also contains scans without tumors, so we can test whether clusters distinguish healthy from
abnormal tissue. Additionally the images are in 2D grayscale-style JPEGs, this keeps the
computation from being super difficult. The simplicity of implementing and the comprehensiveness of the data set is why we choose Kaggle. This dataset is also public and easy to
reproduce, this makes our project reliable. The size of the data supports statistical evaluation
while keeping K-Means easier
