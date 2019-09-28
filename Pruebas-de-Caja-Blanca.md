La primera prueba de caja blanca se realizó sobre la función de rotar las articulaciones articulación.
La función corresponde a:
```javascript
if(e.keyCode==37){
 if( listGru[curGru].tip_rot==0 )
  listGru[curGru].data.rotation.z+=0.1;
 else{
  listPiv[curGru].rotation.x+=0.1;
  if((listPiv[curGru].rotation.x-listPiv[curGru].ang_ini)>listPiv[curGru].ang_lib) 
   listPiv[curGru].rotation.x=listPiv[curGru].ang_ini+listPiv[curGru].ang_lib;
 }
}
else if(e.keyCode==39){
 if( listGru[curGru].tip_rot==0 )
  listGru[curGru].data.rotation.z-=0.1;
 else{
  listPiv[curGru].rotation.x-=0.1;
  if((listPiv[curGru].ang_ini-listPiv[curGru].rotation.x)>listPiv[curGru].ang_lib) 
   listPiv[curGru].rotation.x=listPiv[curGru].ang_ini-listPiv[curGru].ang_lib;
 }
}
```
![](https://github.com/KeilerX/CC55_BRAZOROBOTICO/blob/master/Caja%20Blanca%201.png)

Complejidad ciclomática V(G) = P + 1 = 6 + 1 = 7

Caminos únicos:
- Camino 1: 1-2-3-15
- Camino 2: 1-2-3-6-11-15
- Camino 3: 1-2-3-6-11-14-15
- Camino 4: 1-2-3-6-12-15
- Camino 5: 1-2-4-7-15
- Camino 6: 1-2-4-7-10-15
- Camino 7: 1-2-4-8-15

Casos de prueba:
- Caso 1: e.keyCode != 37, e.keyCode != 39
- Caso 2: e.keyCode != 37, e.keyCode == 39, tip_rot != 0, ang_ini-rotation.x<ang_lib
- Caso 3: e.keyCode != 37, e.keyCode == 39, tip_rot != 0, ang_ini-rotation.x>ang_lib
- Caso 4: e.keyCode != 37, e.keyCode == 39, tip_rot == 0
- Caso 5: e.keyCode == 37, tip_rot != 0, rotation.x-ang_ini<ang_lib
- Caso 6: e.keyCode == 37, tip_rot != 0, rotation.x-ang_ini>ang_lib
- Caso 7: e.keyCode == 37, tip_rot == 0