As discussed with Mathias Legrand, It could be useful to have high level class for simulating the archetypal non smooth dynamical systems. Let us consider for instance
```
LinearComplementaritySystemsNSDS(x0,A,B,C,D)
RelaySystemsNSDS(x0,A,B,C,D)
ContactLagrangianMechanicalSystemsNSDS(q0,v0,M,K,C,H,e)
FrictionContactLagrangianMechanicalSystemsNSDS(q0,v0,M,K,C,H,e,mu)
ContactRigidBodyNSDS(q0,v0,M,e)
FrictionContactRigidBodyNSDS(q0,v0,M,e)
```
This development should be easy. 


We can then think to have also high level simulation classes such as
```
LinearComplementaritySystemsSimulation(t0,T)
```