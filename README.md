# ex-19
# NIKUNJ DEEP UPADHYAY
ENTC B1
25070123081
1. Treemap (Company Department Budget)
Theory
A Treemap is a hierarchical data visualization that represents data using nested rectangles.


Each rectangle represents a category.


The size of the rectangle is proportional to its value (e.g., budget).


Useful for comparing proportions across categories.


Applications:


Budget distribution


Resource allocation


File system visualization



Algorithm


Import required libraries (pandas, plotly.express)


Create dataset with categories and values


Define hierarchy using path


Assign values for sizing


Generate treemap using px.treemap()


Display using fig.show()



2. Dendrogram (Hierarchical Clustering)
Theory
A Dendrogram is a tree-like diagram used to represent hierarchical clustering.


Shows how data points are grouped step-by-step.


Distance between clusters indicates similarity.


Common methods: Ward, Single, Complete linkage


Applications:


Machine learning clustering


Gene analysis


Market segmentation



Algorithm


Import libraries (numpy, matplotlib, scipy)


Prepare dataset


Apply clustering using linkage()


Generate dendrogram using dendrogram()


Label axes and title


Display plot



3. Venn Diagram
Theory
A Venn Diagram shows relationships between sets.


Overlapping regions represent common elements (intersection)


Non-overlapping parts show unique elements


Applications:


Set theory


Probability


Logical analysis



Algorithm


Import libraries (matplotlib, matplotlib_venn)


Define sets A and B


Use venn2() to create diagram


Label sets


Add title


Display diagram



4. Sankey Diagram (Flow Visualization)
Theory
A Sankey Diagram represents flow of quantities between stages.


Width of arrows is proportional to flow quantity


Helps visualize transitions or processes


Applications:


Energy flow


Student progression


Financial tracking



Algorithm


Import plotly.graph_objects


Define nodes (stages)


Define links:


Source indices


Target indices


Flow values




Create Sankey object


Plot using go.Figure()


Display diagram



5. 3D Scatter Plot (Student Performance)
Theory
A 3D Scatter Plot visualizes relationships among three variables.


Each axis represents one variable


Helps identify trends, clusters, and correlations


Applications:


Data analysis


Performance tracking


Scientific visualization



Algorithm


Import libraries (pandas, plotly.express)


Create dataset with 3 variables


Use px.scatter_3d()


Assign axes (x, y, z)


Add title


Display plot



6. Radar Chart (Skill Assessment)
Theory
A Radar Chart (Spider Chart) displays multivariate data in a circular form.


Each axis = one variable


Values plotted radially


Useful for comparing performance across categories


Applications:


Skill assessment


Performance comparison


Survey analysis



Algorithm


Import plotly.graph_objects


Define categories (skills)


Define corresponding values


Use Scatterpolar


Fill area using fill='toself'


Plot using Figure()


Display chart
