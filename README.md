(function() {
  // ===========================
  // BLOQUE 1 - CADENAS (10)
  // ===========================

  // 1) Contar caracteres de una palabra
  function contarCaracteres(cadena) {
    return cadena.length;
  }
  function SerieContarCaracteres(cadenas) {
    for (var i = 0; i < cadenas.length; i++) {
      var resp = contarCaracteres(cadenas[i]);
      console.log('"' + cadenas[i] + '" tiene ' + resp + ' letras.');
    }
  }
  SerieContarCaracteres(['Manzana', 'Pera', 'Sandía']);

  // 2) Contar apariciones de una letra específica
  function contarApariciones(cadena, caracter) {
    var c = 0;
    for (var i = 0; i < cadena.length; i++) {
      if (cadena.charAt(i) === caracter) c++;
    }
    return c;
  }
  function SerieContarApariciones(cadenas, car) {
    for (var i = 0; i < cadenas.length; i++) {
      var resp = contarApariciones(cadenas[i], car);
      console.log("La letra '" + car + "' aparece " + resp + " veces en la cadena '" + cadenas[i] + "'");
    }
  }
  SerieContarApariciones(['Me encanta el café', 'Estudio programación'], 'e');

  // 3) Invertir un texto
  function invertirTexto(cadena) {
    var res = '';
    for (var i = cadena.length - 1; i >= 0; i--) {
      res += cadena.charAt(i);
    }
    return res;
  }
  function SerieInvertirTextos(cadenas) {
    for (var i = 0; i < cadenas.length; i++) {
      console.log(cadenas[i] + ' -> ' + invertirTexto(cadenas[i]));
    }
  }
  SerieInvertirTextos(['Quito', 'Lima']);

  // 4) Comparar longitudes de cadenas
  function compararLongitud(cad1, cad2) {
    if (cad1.length > cad2.length) return "El apellido '" + cad1 + "' tiene más letras.";
    if (cad2.length > cad1.length) return "El apellido '" + cad2 + "' tiene más letras.";
    return 'Ambos apellidos tienen la misma longitud.';
  }
  function SerieCompararLongitudes(pares) {
    for (var i = 0; i < pares.length; i++) {
      var p = pares[i];
      console.log(compararLongitud(p[0], p[1]));
    }
  }
  SerieCompararLongitudes([['García','Pérez'], ['Lopez','Ramirez']]);

  // 5) Iniciales de un nombre completo
  function inicialesNombreCompleto(nombreCompleto) {
    var palabras = nombreCompleto.trim().split(/\s+/);
    var iniParts = [];
    for (var i = 0; i < palabras.length; i++) {
      if (palabras[i].length > 0) iniParts.push(palabras[i].charAt(0).toUpperCase());
    }
    return iniParts.join('.') + '.';
  }
  function SerieIniciales(nombres) {
    for (var i = 0; i < nombres.length; i++) {
      console.log(nombres[i] + ' -> ' + inicialesNombreCompleto(nombres[i]));
    }
  }
  SerieIniciales(['Ana María Torres', 'Juan Carlos Pérez']);

  // 6) Reemplazo de caracteres
  function reemplazarCaracter(cadena, objetivo, nuevo) {
    var res = '';
    for (var i = 0; i < cadena.length; i++) {
      res += (cadena.charAt(i) === objetivo) ? nuevo : cadena.charAt(i);
    }
    return res;
  }
  function SerieReemplazar(cadenas, objetivo, nuevo) {
    for (var i = 0; i < cadenas.length; i++) {
      console.log(cadenas[i] + ' -> ' + reemplazarCaracter(cadenas[i], objetivo, nuevo));
    }
  }
  SerieReemplazar(['Programador', 'Motor'], 'o', '#');

  // 7) Palabra palíndroma
  function esPalindromo(palabra) {
    var s = palabra.toLowerCase().replace(/\s+/g, '');
    var inv = invertirTexto(s);
    return s === inv;
  }
  function SeriePalindromos(cadenas) {
    for (var i = 0; i < cadenas.length; i++) {
      var r = esPalindromo(cadenas[i]) ? 'es palíndromo' : 'no es palíndromo';
      console.log(cadenas[i] + ' -> ' + r);
    }
  }
  SeriePalindromos(['radar', 'oso', 'casa']);

  // 8) Frase con mayor cantidad de caracteres (entre dos)
  function fraseMayor(frase1, frase2) {
    if (frase1.length > frase2.length) return "La frase '" + frase1 + "' tiene más caracteres.";
    if (frase2.length > frase1.length) return "La frase '" + frase2 + "' tiene más caracteres.";
    return 'Ambas frases tienen la misma cantidad de caracteres.';
  }
  function SerieFraseMayor(pares) {
    for (var i = 0; i < pares.length; i++) {
      console.log(fraseMayor(pares[i][0], pares[i][1]));
    }
  }
  SerieFraseMayor([['Me gusta el fútbol', 'Prefiero el baloncesto'], ['Hola', 'Adiós']]);

  // 9) Contar apariciones de un carácter elegido
  function SerieContarCaracterElegido(pares) {
    for (var i = 0; i < pares.length; i++) {
      var texto = pares[i][0];
      var car = pares[i][1];
      console.log('En "' + texto + '" la letra \'' + car + '\' aparece ' + contarApariciones(texto, car) + ' veces.');
    }
  }
  SerieContarCaracterElegido([['Examen de programación','m'], ['Hola mundo','o']]);

  // 10) Dividir oración en palabras
  function dividirOracion(oracion) {
    return oracion.trim().split(/\s+/);
  }
  function SerieDividirOraciones(oraciones) {
    for (var i = 0; i < oraciones.length; i++) {
      var palabras = dividirOracion(oraciones[i]);
      console.log('Oración ' + (i+1) + ': ' + palabras.join(', '));
    }
  }
  SerieDividirOraciones(['Me gusta aprender programación', 'Hola mundo']);


  // ===========================
  // BLOQUE 2 - CADENAS CON ARREGLOS (reutiliza funciones del Bloque 1)
  // ===========================
  // (Se reutilizan las funciones del Bloque 1; aquí hay ejemplos)
  SerieContarCaracteres(['Manzana', 'Pera', 'Sandía']);
  SerieContarApariciones(['Me encanta el café', 'Estudio programación'], 'e');
  SerieInvertirTextos(['Quito', 'Lima']);
  SerieCompararLongitudes([['García','Pérez'], ['Lopez','Ramirez']]);
  SerieIniciales(['Ana María Torres', 'Juan Carlos Pérez']);
  SerieReemplazar(['Programador', 'Motor'], 'o', '#');
  SeriePalindromos(['radar', 'oso', 'casa']);
  SerieFraseMayor([['Me gusta el fútbol', 'Prefiero el baloncesto']]);
  SerieContarCaracterElegido([['Examen de programación','m']]);
  SerieDividirOraciones(['Me gusta aprender programación']);


  // ===========================
  // BLOQUE 3 - PROBLEMAS SECUENCIALES NUMÉRICOS (10)
  // ===========================

  // 17) Calcular el promedio de 5 números
  function promedioCinco(a,b,c,d,e) {
    return (a + b + c + d + e) / 5;
  }
  function SeriePromedioCinco(listas) {
    for (var i = 0; i < listas.length; i++) {
      var nums = listas[i];
      console.log('Promedio = ' + promedioCinco(nums[0], nums[1], nums[2], nums[3], nums[4]));
    }
  }
  console.log('Promedio = ' + promedioCinco(5,7,9,3,6));

  // 18) Contar cuántos de 5 números son impares
  function contarImparesCinco(a,b,c,d,e) {
    var arr = [a,b,c,d,e];
    var cont = 0;
    for (var i = 0; i < arr.length; i++) if (arr[i] % 2 !== 0) cont++;
    return cont;
  }
  console.log('Cantidad de impares = ' + contarImparesCinco(2,5,7,8,10));

  // 19) Leer 5 edades y contar cuántos son mayores de edad
  function contarMayoresCinco(a,b,c,d,e) {
    var arr = [a,b,c,d,e];
    var cont = 0;
    for (var i = 0; i < arr.length; i++) if (arr[i] >= 18) cont++;
    return cont;
  }
  console.log('Mayores de edad: ' + contarMayoresCinco(15,22,18,30,12));

  // 20) Buscar un valor en 4 números
  function buscarValorEnCuatro(a,b,c,d, valor) {
    return (a === valor || b === valor || c === valor || d === valor);
  }
  console.log('El valor 15 ' + (buscarValorEnCuatro(4,8,15,23,15) ? 'existe.' : 'no existe.'));

  // 21) Concatenar 3 palabras
  function concatenarTres(a,b,c) {
    return a + ' ' + b + ' ' + c;
  }
  console.log(concatenarTres('Me','gusta','programar'));

  // 22) Calcular el cubo de 3 números
  function cuboTres(a,b,c) {
    return [Math.pow(a,3), Math.pow(b,3), Math.pow(c,3)];
  }
  console.log(cuboTres(2,3,4).join(', '));

  // 23) Mostrar tabla de multiplicar de un número (del 1 al 10)
  function tablaMultiplicar(n) {
    var t = [];
    for (var i = 1; i <= 10; i++) t.push(n * i);
    return t;
  }
  console.log('Tabla de 5: ' + tablaMultiplicar(5).join(', '));

  // 24) Calcular factorial de un número
  function factorial(n) {
    if (n < 0) return null;
    var res = 1;
    for (var i = 2; i <= n; i++) res *= i;
    return res;
  }
  console.log('4! = ' + factorial(4));

  // 25) Leer 4 números y mostrar los que sean pares
  function paresDeCuatro(a,b,c,d) {
    var arr = [a,b,c,d];
    var pares = [];
    for (var i = 0; i < arr.length; i++) if (arr[i] % 2 === 0) pares.push(arr[i]);
    return pares;
  }
  console.log(paresDeCuatro(3,8,11,14).join(', '));

  // 26) Sumar 2 grupos de 3 números (A y B)
  function sumarGruposTres(A, B) {
    return [A[0] + B[0], A[1] + B[1], A[2] + B[2]];
  }
  console.log('C = [' + sumarGruposTres([2,4,6],[1,3,5]).join(', ') + ']');


  // ===========================
  // BLOQUE 4 - PROBLEMAS NUMÉRICOS CON ARREGLOS (10)
  // ===========================

  // 17) Promedio de un arreglo
  function promedioArreglo(arr) {
    if (!Array.isArray(arr) || arr.length === 0) return 0;
    var s = 0;
    for (var i = 0; i < arr.length; i++) s += arr[i];
    return s / arr.length;
  }
  console.log('El promedio es ' + promedioArreglo([5,7,9,3,6]));

  // 18) Contar impares en un arreglo
  function contarImparesArreglo(arr) {
    var c = 0;
    for (var i = 0; i < arr.length; i++) if (arr[i] % 2 !== 0) c++;
    return c;
  }
  console.log('Cantidad de impares: ' + contarImparesArreglo([2,5,7,8,10]));

  // 19) Mayores de edad en un arreglo
  function contarMayoresArreglo(arr) {
    var c = 0;
    for (var i = 0; i < arr.length; i++) if (arr[i] >= 18) c++;
    return c;
  }
  console.log('Mayores de edad: ' + contarMayoresArreglo([15,22,18,30,12]));

  // 20) Buscar valor en un arreglo
  function buscarValorEnArreglo(arr, valor) {
    for (var i = 0; i < arr.length; i++) if (arr[i] === valor) return true;
    return false;
  }
  console.log('El valor 15 ' + (buscarValorEnArreglo([4,8,15,23],15) ? 'sí existe en el arreglo.' : 'no existe en el arreglo.'));

  // 21) Concatenar palabras de un arreglo
  function concatenarArreglo(arr) {
    return arr.join(' ');
  }
  console.log(concatenarArreglo(['Me', 'gusta', 'programar']));

  // 22) Cubo de elementos en arreglo
  function cuboArreglo(arr) {
    var res = [];
    for (var i = 0; i < arr.length; i++) res.push(Math.pow(arr[i], 3));
    return res;
  }
  console.log(cuboArreglo([2,3,4]).join(', '));

  // 23) Tabla de multiplicar de elementos
  function tablasParaArreglo(arr) {
    var res = {};
    for (var i = 0; i < arr.length; i++) {
      var n = arr[i];
      res[n] = tablaMultiplicar(n);
    }
    return res;
  }
  var tablas = tablasParaArreglo([3,5]);
  for (var key in tablas) {
    if (tablas.hasOwnProperty(key)) {
      console.log('Tabla de ' + key + ': ' + tablas[key].join(', '));
    }
  }

  // 24) Factorial de elementos en arreglo
  function factorialArreglo(arr) {
    var res = [];
    for (var i = 0; i < arr.length; i++) res.push(factorial(arr[i]));
    return res;
  }
  console.log(factorialArreglo([4,6]).join(', '));

  // 25) Copiar pares a otro arreglo
  function copiarPares(arr) {
    var pares = [];
    for (var i = 0; i < arr.length; i++) if (arr[i] % 2 === 0) pares.push(arr[i]);
    return pares;
  }
  console.log(copiarPares([3,8,11,14,25]).join(', '));

  // 26) Suma de dos arreglos
  function sumaDosArreglos(A, B) {
    var n = Math.min(A.length, B.length);
    var C = [];
    for (var i = 0; i < n; i++) C.push(A[i] + B[i]);
    return C;
  }
  console.log('C = [' + sumaDosArreglos([2,4,6],[1,3,5]).join(', ') + ']');

  // FIN
})();
