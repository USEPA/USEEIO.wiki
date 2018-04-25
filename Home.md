The USEEIO modeling framework allows users to generate components of input-output
and environmentally-extended input-output models as has been described for the US EPA's USEEIO
model ([Yang, Ingwersen et al. 2017](http://doi.org/10.1016/j.jclepro.2017.04.150)). IO model
components are generally built from raw source data in the form of static datasets or
collected via web services from original providers, which are US federal government agencies.
Assembly of all prepared components is done using simple commands from the useeiopy module (see
[this example](https://github.com/USEPA/USEEIO/blob/master/example/useeiopyExample.py)) that 
draw in functionality from the [IO Model Builder](https://github.com/usepa/io-model-builder) (iomb).
