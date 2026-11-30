\ifndef{lfmFirstOrderCovariance}
\define{lfmFirstOrderCovariance}

\editme

\subsection{First-Order Latent Force Model Covariance}

\define{formula}{\frac{\text{d}\mappingFunction_i(t)}{\text{d}t} + D_i \mappingFunction_i(t) = S_i u(t)}

\loadcode{lfm_first_order_cov}{mlai}

\setupplotcode{import mlai.plot as plot
import mlai
import numpy as np}

\plotcode{kernel = mlai.Kernel(function=mlai.lfm_first_order_cov,
                     name='First-Order Latent Force Model',
                     shortname='lfm_first_order',
                     formula='\formula',
                     D=[0.5, 1.5],
                     S=[1.0, 0.8],
                     lengthscale=0.5)

x = np.linspace(0, 5, 50)[:, None]
plot.multi_output_covariance_func(kernel, x=x, num_outputs=2, shortname='lfm_first_order', diagrams='\writeDiagramsDir/kern/')}

\includecovariance{lfm_first_order}{\formula}{First-order latent force model covariance function.}

\endif
