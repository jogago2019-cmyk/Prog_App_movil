# TRABAJO PRÁCTICO Nº 2 Modularizacion-menu de botones

### main
```dart
import 'package:flutter/material.dart';
import 'botones.dart';
import 'colores.dart';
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

            Botones.crearboton(200, 50, colorBoton.azul,"Oceano Pacifico"),
            Botones.crearboton(200, 50, colorBoton.rojo, "Oceano Atlantico"),
            Botones.crearboton(200, 50, colorBoton.verde,"Oceano Indico"),
          ],
        ),
      ),
    );
}}
```

### colores
```dart
import 'package:flutter/material.dart';

class colorBoton{
static const Color rojo = Color(0xFFFF0000);
static const Color verde = Color(0xFF00FF00);
static const Color azul = Color(0xFF0000FF);
}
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