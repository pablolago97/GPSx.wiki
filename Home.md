Welcome to the GPSx wiki!

Primer paso ---> Elegimos la ActivityMaps e implementamos estas interface OnMapReadyCallback, GoogleMap.OnMapClickListener, GoogleApiClient.OnConnectionFailedListener, GoogleApiClient.ConnectionCallbacks.

Segundo paso ---> Creamos una marca en el punto que queramos (addMarker) y la ocultamos (setVisible(false)) (SOLO SE PUEDE VER A MENOS DE 20M)

Tercer paso ---> Cambiamos los permisos del Manifest y del Gradle (En el método de onMapReady() indicamos los permisos de localización al usuario.)

Cuarto paso ---> Añadimos el Circle circle = mMap.addCircle(circleOptions);

Quinto paso ---> Creamos el metodo calcularDistancia(). Con las variables updateUI() y las del punto podemos calcular la distancia en metros. Acto seguido indicamos una condición para que se muestre o no la marca en el mapa.

Este método se lo pasaremos a onMapClick() junto con upDateUI(), para que al tocar en el mapa este actualice las variables de nuestra posición y calcule la nueva distancia.

Sexto paso ---> Implementación del Código QR.


