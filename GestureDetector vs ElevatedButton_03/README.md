# TRABAJO PRÁCTICO Nº 3 GestureDetector vs ElevatedButton_03

### main
```dart
import 'package:flutter/material.dart';
import 'botones.dart';
import 'colores.dart';
import 'BotonConteiner.dart';
import 'ElevatedBootoon.dart';
void main() {
  runApp(const MainApp());
}

class MainApp extends StatelessWidget {
  const MainApp({super.key});

  @override
  Widget build(BuildContext context) {
    return const MaterialApp(
      home: Index()
    );
  }
}

class Index extends StatelessWidget {
  const Index({super.key});

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: Center(
        child: Column(
          mainAxisAlignment: MainAxisAlignment.center,
          children: [
            Text("Cual es el oceano mas grande del mundo?", style: TextStyle(fontSize: 44, fontWeight: FontWeight.bold)),

            Botones.crearboton(200, 50, ColorBoton.azul,"Oceano Pacifico"),
            Botones.crearboton(200, 50, ColorBoton.rojo, "Oceano Atlantico"),
            Botones.crearboton(200, 50, ColorBoton.verde,"Oceano Indico"),
            Botonconteiner(),
            Elevatedbooton(),
          
          ],
        ),
      ),
    );
}}
```

### botones
```dart
import 'package:flutter/material.dart';
class Botones {

static Widget crearboton(double ancho, double alto, Color color,String txt){
  return Container(
    width: ancho,
    height: alto,
    margin: EdgeInsets.symmetric(horizontal: 10, vertical: 5),
    padding: EdgeInsets.symmetric(horizontal: 20, vertical: 14),
    decoration: BoxDecoration(
      color: color,
      borderRadius: BorderRadius.circular(10),
      boxShadow:[
        BoxShadow(
          color: Colors.black12,
          spreadRadius: 10,
          blurRadius: 20,
          offset: Offset(0, 5),
        ),
      ],
    ),

    child: Text(txt, style: TextStyle(color: Colors.white, fontSize: 16),),
  );
}
}

```
### BotonConteiner
```dart
import 'package:flutter/material.dart';
import 'botones.dart';
import 'colores.dart';

class Botonconteiner extends StatefulWidget {
  const Botonconteiner({super.key});

  @override
  State<Botonconteiner> createState() => _BotonconteinerState();
}

class _BotonconteinerState extends State<Botonconteiner> {

  @override
  Widget build(BuildContext context) {

    return GestureDetector(

      onTap: () {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar( content: Text('Container tocado'), ),
        );
      },
      child: Botones.crearboton(200, 50, ColorBoton.azul, 'GestureDetector'),
    );
  }
}

```
### ElevatedBootoon
```dart
import 'package:flutter/material.dart';


class Elevatedbooton extends StatefulWidget {
  const Elevatedbooton({super.key});

  @override
  State<Elevatedbooton> createState() => _ElevatedbootonState();
}
class _ElevatedbootonState extends State<Elevatedbooton> {

  @override
  Widget build(BuildContext context) {

    return ElevatedButton(
      onPressed: () {
        ScaffoldMessenger.of(context).showSnackBar(
          const SnackBar(content: Text('Container tocado') )
        ); },
    
        child: const Text(  "Elevated Button", style: TextStyle( color: Colors.white,  fontSize: 18, fontWeight: FontWeight.bold,  ), ),);
      
  }
}

```
### colores
```dart
import 'package:flutter/material.dart';

class ColorBoton{
static const Color rojo = Color(0xFFFF0000);
static const Color verde = Color(0xFF00FF00);
static const Color azul = Color(0xFF0000FF);
}
```