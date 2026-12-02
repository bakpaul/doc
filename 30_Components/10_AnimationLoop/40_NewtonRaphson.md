NewtonRaphson
=======================

This component belongs to the category of [AnimationLoop](../../../simulation-principles/animation-loop/).

The NewtonRaphson is currently the only animation loop capable of soving for non-linear constitutive law in dynamics, as it implements a Newton-Raphson algorithm. this algorithm is a root finding algorithm, the root to find here being the residual of 1) the dynamics and 2) the integration scheme. For more explanaiton here please refere to the page on [integration schemes](../../../simulation-principles/system-resolution/integration-scheme/).

The current implementation is a first iteration toward a full non-linear timestepping solver. For now the constraints are solved only after the dynamic has been solved non-linearly, meaning that to solve the constraints only the linearization of the last Newton step is taken into account. This can lead to some instability for large timestep when using projective of Lagrangian-based constraints along with highly non-linear constitutive law. 

The component implements a [backtracking line search algorithm](https://en.wikipedia.org/wiki/Backtracking_line_search), launched after each step of the Newton. It currently implements a hard-coded stopping criteria based on the Armijo's condition. 

Finally, to help convergence of the solver, when solving for dynamics, a new type of component has been introduced : the UnknownPredictor. This component will provide a first guess where to start the Newton in the form of a first 'unknown' that is then integrated properly by the integration scheme. This object is then attached directly to the integration scheme:

``` xml
<EulerImplicitIntegrationScheme name="backward_Euler"  unknownPredictor="@UnknownPredictor" /> 
<ConstantVelocityPredictor name="UnknownPredictor" /> 
```

Usage
-----

The NewtonRaphson can be used for any type of simulation, it only enables to ocmpute non-linear behavior with large time step in a more precisely and in a more stable way.

It is actually capapble of replacing athe two most common animation loop in any scene as it behaves the same as the DefaultAnimationLoop woth the following parameters: 
``` xml
<NewtonRaphson maxNbIterationsNewton="1" maxNbIterationsLineSearch="0" alwaydAdvanceTime="true" /> 
<== (equivalent) ==> 
<DefaultAnimationLoop/>
```
And it behaves the same as the FreeMotionAnimationLoop when used with the following parameters : 
``` xml
<NewtonRaphson maxNbIterationsNewton="1" maxNbIterationsLineSearch="0" alwaydAdvanceTime="true" /> 
<GenericConstraintSolver />
<== (equivalent) ==> 
<FreeMotionAnimationLoop/>
<GenericConstraintSolver />
```
