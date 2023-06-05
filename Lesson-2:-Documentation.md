# Introduction

Scientific communication has evolved beyond journal publications. Today we can augment our research presentation with working code, useable datasets, and project websites that are interactive. Capitalizing on these additional mediums makes our work more accessible, and by extension, more impactful. In this lesson, we will be going over some documentation standards and expectations for projects that will vastly enhance the accessibility of your work. You should think of your research in part as a deliverable product. In the end, your goal should be to publish results alongside useable tools.

# Developing a Codebase

If you are going to be working on a new project with a blank repository, you're in luck! Here you have complete agency (with the consent of your team members) as to how the program will be designed and which languages will be used to create it. We suggest that you choose a language that you can develop quickly in, but one that is also open source to eliminate the possibility of versioning issues. For instance if you are choosing between developing in Python or Matlab, choose Python. 

Why? 
 1) It is an open-source programming language which makes it accessible and easy to update
 2) It has all the same functionality as matlab (with appropriate packages installed)
 3) You can run your code alongside markdown blocks for better readibility (e.g. JupyterNoteboks)

If you are joining a project with a well-developed codebase, you enjoy the advantage of not having to come up with the design from scratch. The file structure, programming languages, and dependencies are already established for you. 


Integrated Development Environments (IDEs) are critical to efficiently writing and debugging code. Here are some free IDE recommendations for different open source programming languages.


| Language  | IDE |
| ------------- | ------------- |
| Python  | [PyCharm](https://www.jetbrains.com/pycharm/) |
| Java  | [IntelliJ](https://www.jetbrains.com/idea/) | 
| HTML/Javascript/CSS  | [Visual Studio Code](https://code.visualstudio.com/)  | 
| C/C++  | [Visual Studio](https://visualstudio.microsoft.com/vs/)  |
| R | [RStudio](https://www.rstudio.com/products/rstudio/) |

As a general text editor, we recommend [Atom](https://atom.io/)

If you do choose to use Python for your project, here are a few helpful steps for getting started

- install [conda](https://conda.io/projects/conda/en/latest/user-guide/install/index.html)
- open a conda terminal and install the following python packages
  - `conda install JupyterNotbebook`
  - `conda install numpy`
  - `conda install matplotlib`
  - `conda install scipy`
- install PyCharm
- Creating Conda environments

# Project Documentation Standards
  - making a wiki page for weekly progress reports
  - maintaining a webpage for your project repository
  - including refernces and a page for further learning (curate the research papers that have been helpful to your journey)
  - [Zenodo](https://zenodo.org/)

# Code Documentation standards
  - file organization
  - naming conventions:
    - variables: snake case e.g. `my_var`
    - class names: upper case camel e.g `MyClass`
    - constants: capitalized with underscores e.g. `MY_CONSTANT`
  - commenting code
    - function descriptions at head
    - function input argument descriptions and accepted types at head
    - function output descriptions and types at head


# Data Documentation Standards

If you are using a dataset for your work, you should cite the dataset and include the code that processes it in your project repository (even the code that does data cleaning/organization). 

If you are creating your own dataset, then you should host it on an open source data platform and fill out the metadata fields thoroughly. Some free platforms for hosting your data include:

- [Kaggle](https://www.kaggle.com/datasets)
- [Dryad Data](https://datadryad.org/stash)

These platforms will also give you a doi which you can cite in your manuscript so people can easily access your data.

# Conventions for Mathematical Notation

When it comes to mathematical notation, your priority should always be to choose the notation that most precisely and concisely expresses the theory underpinning your research. That said, we have established a few guidelines that should serve as first-pass when drafting manuscripts so that everyone in our lab is on the same page about the mathematical objects being defined.

- Differential elements should go at the end of the integrand. Example:

Correct ✔️ 

$$ \int x^2 dx $$  

Incorrect ❌ 

$$ \int dx x^2 $$ 

- Numerical column vectors should be represented with boldface lowercase alphabetical letters, not overarrows. Example:

Correct ✔️ 

$$ \mathbf{x} = [x_1, x_2, ..., x_n]^{\intercal} $$

Incorrect ❌ 

$$  \vec{x} = [x_1, x_2, ..., x_n]^{\intercal}$$

- Numerical matrices should be represented with uppercase alphabetical letters. Example:

$$ 
A = 
\begin{bmatrix}
a_{11} & a_{12} \\
a_{21} & a_{22}
\end{bmatrix}
$$

- Numerical vector inner-products should be represented as a row vector times a column vector by using the transpose or dagger symbols (depending on the field of the vectors). Example:

$$ 
\begin{align}
    &\mathbf{x}^{\intercal} \mathbf{y}\\
    &\mathbf{x}^{\dagger} \mathbf{y}
\end{align}
$$

- Numerical vector outer-products should be represented as a column vector times a row vector by using the transpose or dagger symbols (depending on the field of the vectors). Example:

$$ 
\begin{align}
    &\mathbf{x} \mathbf{y}^{\intercal}\\
    &\mathbf{x} \mathbf{y}^{\dagger}
\end{align}
$$


- function inner-products should be represented with angle brackets. Example:

$$ \langle f , g \rangle = \int f(x)^{*} g(x) dx $$

- The Hadadamard product (point-wise multiplication) between two matrices of the same dimension is denoted as:

$$
A \odot B
$$

- Functions of continuous variables should use parentheses:

$$ f(x) $$

- Functions of discrete variables should use square brackets:

$$ f[x] $$

- We will use Einstein summation notation for representing tensor multiplication

$$ 
   X _{i j k} Y ^{j k} _{\ell} = \sum _{j k}  X _{i j k} Y _{\ell} ^{j k} = Z _{i \ell}
$$


- when do we use greek symbols? 
    - Generally for non-variable scalars
    - Probability distribution parameters
- Common probability letters:
	- $\mathbf{\mu}$ denotes mean
	- $\Sigma$ denotes covariance matrix
	- $\sigma$ denotes standard deviation
	- $\sigma^2$ denotes variance


# Making Figures
There are tons of resources on how to make good scientific figures. Below are a few for your convenience:
- *Make sure you prioritize saving figure in .SVG (scalable vector graphic) format*. This filetype is not a pixel-based graphic (like .PNG or .JPG) but vector-based graphic (written in XML language). Therefore it does not pixelate when you zoom. Instead it is infinitely resolved. Saving your figures in this way ensures that your digital publications are of the highest quality. 
- [Designing Effective Scientific Figures](https://bioinformatics-core-shared-training.github.io/effective-figure-design/)
- [Ten Simple Rules for Better Figures](https://journals.plos.org/ploscompbiol/article?id=10.1371/journal.pcbi.1003833)
