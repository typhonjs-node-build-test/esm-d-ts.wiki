`esm-d-ts` can be configured for type declaration AST transformation during generation and in a postprocessing stage. 
Working with AST transformation is an involved process, but provides capabilities that aren't presently supported by the Typescript compiler / `tsc`.
Transformation occurs during generation through defining `tsTransformers` in a config file. Postprocessing is configured through defining `postprocess` in a config file. 

### `tsTranformers`:
