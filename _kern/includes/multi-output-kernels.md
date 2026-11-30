\ifndef{multiOutputKernels}
\define{multiOutputKernels}

\editme

\subsection{Kernels for Vector-Valued Outputs: A Review}

\subsection{Kronecker Structure GPs}

-   Kronecker structure leads to several multi-output models:
    $$
    (\kernelMatrix(\inputVector, \inputVector^\prime))_{\dataIndex, \dataIndex^\prime} = \kernelScalar(\inputVector, \inputVector^\prime)\kernelScalar_T(\dataIndex, \dataIndex^\prime),
    $$
    where $\kernelScalar$ takes $\inputVector$ as input and $\kernelScalar_T$ takes the output index $\dataIndex$.

-   We can view multiple-output covariance functions as scalar covariance functions with an augmented input.

-   Alongside $\inputVector$, we pass the index $\dataIndex$ associated with the *output* of interest.

\subsection{Separable Covariance Functions}

-   Taking $\coregionalizationMatrix = \mappingMatrix\mappingMatrix^\top$ gives a matrix expression across outputs:
    $$
    \kernelMatrix(\inputVector, \inputVector^\prime) = \kernelScalar(\inputVector, \inputVector^\prime)\coregionalizationMatrix,
    $$
    where $\coregionalizationMatrix$ is a $\dataDim \times \dataDim$ symmetric positive semi-definite matrix.

-   $\coregionalizationMatrix$ is called the *coregionalization* matrix.

-   We call this class of covariance functions *separable* due to their product structure.

\subsection{Sum of Separable Covariance Functions}

-   A more general class of kernels takes the sum of separable components:
    $$
    \kernelMatrix(\inputVector, \inputVector^\prime) = \sum_{j=1}^\latentDim \kernelScalar_j(\inputVector, \inputVector^\prime)\coregionalizationMatrix_j.
    $$

-   Over a dataset $\inputMatrix$, this can be written using Kronecker products as
    $$
    \kernelMatrix(\inputMatrix, \inputMatrix) = \sum_{j=1}^\latentDim \coregionalizationMatrix_j \otimes \kernelScalar_j(\inputMatrix, \inputMatrix).
    $$

-   This resembles adding several Kalman filter-type models together, each with a different set of latent functions.

-   We call this class of kernels *sum of separable* (SoS) kernels.

\subsection{Geostatistics}

-   Gaussian process regression in geostatistics is called *kriging*.

-   Multi-output GPs originated in geostatistics, where prediction over vector-valued output data is known as *cokriging*.

-   The model in geostatistics is known as the *linear model of coregionalization* (LMC, @Journel:miningBook78; @Goovaerts:book97).

-   Most machine learning multi-task models can be placed in the context of the LMC.

\subsection{Weighted Sum of Latent Functions}

-   In the linear model of coregionalization (LMC), outputs are expressed as linear combinations of independent random functions.

-   Each output $\mappingFunction_\dataIndex$ is written as a linear sum
    $$
    \mappingFunction_\dataIndex(\inputVector) = \sum_{j=1}^\latentDim w_{\dataIndex, j} u_j(\inputVector),
    $$
    where the latent functions $u_j(\inputVector)$ are independent with covariance functions $\kernelScalar_j(\inputVector, \inputVector^\prime)$ for $j \neq j^\prime$.

\subsection{Kalman Filter Special Case}

-   The Kalman filter is a special case of the LMC where $u_i(\inputVector) \rightarrow x_i(t)$, moving from a general input space to time.

-   In matrix notation:
    1.  Kalman filter: $\mappingFunctionMatrix = \mappingMatrix\inputMatrix$
    2.  LMC: $\mappingFunctionMatrix = \mappingMatrix\mathbf{U}$

    where the rows of $\mappingFunctionMatrix$, $\inputMatrix$, and $\mathbf{U}$ contain $\latentDim$ samples from their corresponding functions at each time (Kalman filter) or spatial location (LMC).

\subsection{Intrinsic Coregionalization Model}

-   When a single covariance function is used for all latent functions (as in the Kalman filter), we obtain the *intrinsic coregionalization model* (ICM, @Goovaerts:book97).

-   The kernel matrix corresponding to a dataset $\inputMatrix$ takes the form
    $$
    \kernelMatrix(\inputMatrix, \inputMatrix) = \coregionalizationMatrix \otimes \kernelScalar(\inputMatrix, \inputMatrix).
    $$

\include{_kern/includes/icm-covariance.md}

\subsection{Autokrigeability}

-   If outputs are noise-free, maximum likelihood estimation is equivalent to independent fits of $\coregionalizationMatrix$ and $\kernelScalar(\inputVector, \inputVector^\prime)$ [@Helterbrand:universalCR94].

-   In geostatistics this is known as *autokrigeability* [@Wackernagel:multivariate03].

-   In multi-task learning it is known as the cancellation of inter-task transfer [@Bonilla:multi07].

\subsection{Linear Model of Coregionalization}

-   The LMC combines multiple ICM components with different base kernels and coregionalization matrices:
    $$
    \kernelMatrix(\inputMatrix, \inputMatrix) = \sum_{q=1}^Q \coregionalizationMatrix_q \otimes \kernelScalar_q(\inputMatrix, \inputMatrix).
    $$

-   In machine learning, LMC is used for multivariate regression; in statistics, it is used for computer emulation of multivariate computer codes.

-   Setting $\coregionalizationMatrix = \eye_\dataDim$ assumes outputs are conditionally independent given the parameters $\parameterVector$ [@Minka:learningtolearn97; @Lawrence:learning04; @Kai:multitask05].

\include{_kern/includes/lmc-covariance.md}

\subsection{Semiparametric Latent Factor Model}

-   In the semiparametric latent factor model (SLFM, @Teh:semiparametric05), each coregionalization matrix has rank 1:
    $$
    \kernelMatrix(\inputMatrix, \inputMatrix) = \sum_{j=1}^\latentDim \mappingVector_{:, j}\mappingVector_{:, j}^\top \otimes \kernelScalar_j(\inputMatrix, \inputMatrix).
    $$

-   Like the Kalman filter, each output is a linear combination of latent functions, but each latent function has its own covariance function.

-   @Teh:semiparametric05 use an exponentiated quadratic kernel with a characteristic length-scale for each input dimension.

\include{_kern/includes/slfm-covariance.md}

\subsection{Latent Force Models}

-   The ICM, LMC, and SLFM combine latent functions *instantaneously* through linear weights.

-   In physical and biological systems, outputs often respond to shared latent inputs through differential equations rather than instantaneous mixing [@Alvarez:lfm09; @Alvarez:llfm13].

-   Each output $\mappingFunction_i(t)$ is then a convolution of a shared latent force $u(t)$ with the Green's function $G_i(t - \tau)$ of a linear differential operator:
    $$
    \mappingFunction_i(t) = \int_0^t G_i(t - \tau) u(\tau) \, \text{d}\tau.
    $$

-   Because $u(t)$ is a Gaussian process and the convolution is linear, the resulting outputs form a multi-output Gaussian process with a physically structured cross-covariance function.

\include{_kern/includes/lfm-first-order-covariance.md}

\include{_kern/includes/lfm-second-order-covariance.md}

\subsection{Gaussian Processes for Multi-task, Multi-output, and Multi-class}

-   @Bonilla:multi07 apply the ICM to multi-task learning using a PPCA-like form for $\coregionalizationMatrix$.

-   They analyse the autokrigeability effect as the cancellation of inter-task transfer, and connect the multi-task GP to the ICM, SLFM, and LMC.

\subsection{Multitask Classification}

-   Early work focused on outputs that are conditionally independent given the hyperparameters $\boldsymbol{\phi}$ [@Minka:learningtolearn97; @Williams:multiclass98; @Lawrence:learning04; @Seeger:multiple04; @Kai:multitask05; @Rasmussen:book06].

-   @Skolidis:multiclass11 apply the intrinsic coregionalization model to multi-class classification by introducing a probit noise model as the likelihood.

-   The posterior distribution is no longer analytically tractable, so approximate inference is required.

\subsection{Computer Emulation}

-   A statistical model can serve as a surrogate for a computationally expensive computer simulation.

-   @Higdon:high08 use the linear model of coregionalization to model images representing the implosion of steel cylinders.

-   @Conti:multi09 use the ICM to emulate a vegetation model, the Sheffield Dynamic Global Vegetation Model [@Woodward:vegetation98].

\endif
