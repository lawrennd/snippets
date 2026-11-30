\ifndef{lfmSecondOrderCovariance}
\define{lfmSecondOrderCovariance}

\editme

\subsection{Second-Order Latent Force Model Covariance}

\define{formula}{m_i \frac{\text{d}^2\mappingFunction_i(t)}{\text{d}t^2} + c_i \frac{\text{d}\mappingFunction_i(t)}{\text{d}t} + k_i \mappingFunction_i(t) = S_i u(t)}

\loadcode{lfm_second_order_cov}{mlai}

\setupplotcode{import mlai.plot as plot
import mlai
import numpy as np}

\plotcode{kernel = mlai.Kernel(function=mlai.lfm_second_order_cov,
                     name='Second-Order Latent Force Model',
                     shortname='lfm_second_order',
                     formula='\formula',
                     mass=[1.0, 1.0],
                     damper=[0.5, 2.5],
                     spring=[2.0, 1.0],
                     S=[1.0, 1.0],
                     lengthscale=0.5)

x = np.linspace(0, 5, 50)[:, None]
plot.multi_output_covariance_func(kernel, x=x, num_outputs=2, shortname='lfm_second_order', diagrams='\writeDiagramsDir/kern/')}

\includecovariance{lfm_second_order}{\formula}{Second-order latent force model covariance function.}

\endif
