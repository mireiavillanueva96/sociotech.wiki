`

var txt = 0; // indice del texto-pregunta
var r = null;  // la respuesta generada mediante los botones

var bY, bN, txt_div;

void setup(){

  txt_div = createDiv("DIAGRAMA DE FLUJO SUPERPOP");
  bY = createButton('si');
  bY.mousePressed(function(){r=true;});
  bN = createButton('no');
  bN.mousePressed(function(){r=false;});

}

void draw(){  //como redirecciona segun tu respuesta

  if (txt==1 && r==true){
    txt = 4;
    r = null;
  }
  else if (txt==1 && r==false){
    txt = 2;
    r = null;
  }
  else if (txt==2 && r==true){
    txt = 3;
    r = null;
  }
  else if (txt==2 && r==false){
    txt = 6;
    r = null;
  }
  else if (txt==3 && r==true){
    txt = 12;
    r = null;
  }
  else if (txt==3 && r==false){
    txt = 7;
    r = null;
  }
  else if (txt==4 && r==true){
    txt = 5;
    r = null;
  }
  else if (txt==4 && r==false){
    txt = 8;
    r = null;
  }
  else if (txt==5 && r==true){
    txt = 9;
    r = null;
  }
  else if (txt==5 && r==false){
    txt = 2;
    r = null;
  }
  else if (txt==6 && r==true){
    txt = 7;
    r = null;
  }
  else if (txt==6 && r==false){
    txt = 3;
    r = null;
  }
  else if (txt==7 && r==true){
    txt = 13;
    r = null;
  }
  else if (txt==7 && r==false){
    txt = 3;
    r = null;
  }
  else if (txt==8 && r==true){
    txt = 9;
    r = null;
  }
  else if (txt==8 && r==false){
    txt = 6;
    r = null;
  }
  else if (txt==9 && r==true){
    txt = 11;
    r = null;
  }
  else if (txt==9 && r==false){
    txt = 10;
    r = null;
  }
  else if (txt==10 && r==true){
    txt = 11;
    r = null;
  }
  else if (txt==10 && r==false){
    txt = 6;
    r = null;
  }
  else if (txt==11 && r==true){
    txt = 14;
    r = null;
  }
  else if (txt==11 && r==false){
    txt = 7;
    r = null;
  }

}


  // renderizar el texto en funcion del indice
  if(txt == 1){
    txt_div.html("el cuento de adas...");
  }
  else if(txt == 2){
    txt_div.html("con ella te partes de risa...");
  }
  else if(txt == 3){
      txt_div.html("C");
  }
  else if(txt == 4){
    txt_div.html("D");
  }
  else if(txt == 5){
      txt_div.html("E");
  }
  else if(txt == 6){
    txt_div.html("F");
  }
  else if(txt == 7){
      txt_div.html("G");
  }
  else if(txt == 8){
    txt_div.html("H");
  }
  else if(txt == 9){
      txt_div.html("I");
  }
  else if(txt == 10){
    txt_div.html("J");
  }
  else if(txt == 11){
      txt_div.html("J");
  }
  else if(txt == 12){
      txt_div.html("X");
  }
  else if(txt == 13){
      txt_div.html("Y");
  }
  else if(txt == 14){
      txt_div.html("Z");
  }

  //else if...



}
`