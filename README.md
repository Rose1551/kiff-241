<!DOCTYPE html>
<html lang="fr">
<head>
  <meta charset="UTF-8">
  <title>Mes valeurs</title>
  <style>
    body {
      font-family: Arial, sans-serif;
      background: white ;
      display: flex;
      justify-content: center;
      padding-top: 50px;
    }
    .box {
      background: linear-gradient(to right bottom, red,black,black,black,blue,blue);
      width: 340px;
      padding: 25px;
      border: none;
      border-radius: 30px;
      box-shadow: 0 4px 10px rgba(0,0,0,0.55);
    }
    .box h2 {
      margin-top: 0;
      text-align: center;
      color:white
    }
    .box label {
      display: block;
      margin-left: 45%;
      font-weight: bold;
      color:white
    }
    .box input {
      width: 25%;
      padding: 8px;
      box-sizing: border-box;
      border:none;
      border-radius: 40px;
      margin-left: 34.1%;
      color:white;
      background-color:transparent;
      font-weight:bold;
      box-shadow: 2px 1px 2px 1px red;
      text-align:center
      
    }
    .box button {
      margin-top: 18px;
      width: 100%;
      padding: 12px;
      background: transparent;
      box-shadow: 0 4px 10px rgba(0,0,0,0.5);
      font-weight:bold;
      color: white;
      border: none;
      border-radius: 4px;
      font-size: 16px;
      cursor: pointer;
    }
    .box button:hover {
      box-shadow:none;
      background: linear-gradient(to right,  transparent, white, transparent);
    }
    
    #resultat{display:none;
      color:white;
      text-align:center}
    
    .ligne-resultat {
  
      padding: 7px ;
      margin: 7px ;
      border: 2px solid white;
      border-radius: 50px;
      background: rgba(255,255,255,0.15);
      font-weight: bold;
      text-align: center;
      color: white;
      width: fit-content;
	  margin: 7px auto;
    }
  </style>
</head>
<body>
	<div id="formulaire">
      <div class="box">
        <h2>Inserez les valeurs de chaque variable</h2>
        <br><br>
        <label for="a">A</label>
        <input type="number" step="any" id="a">
        <br><br>
        <label for="b">B</label>
        <input type="number" step="any" id="b">
        <br><br>
        <label for="c">C</label>
        <input type="number" step="any" id="c">
        <br><br>
        <label for="d">D</label>
        <input type="number" step="any" id="d">
        <br><br>
        <button id="btnConfirmer">Confirmer</button>


      </div>
  	</div>
    
	<div id="resultat" class="box">
    	<h2>Résultats de l'Algorithme</h2>
			<div id="zoneResultat">
            
            
            
            </div>
    		<button id="btnRetour">Retour</button>
    
    </div>
 <script>
     const inputA= document.getElementById("a");
     const inputB= document.getElementById("b");
     const inputC= document.getElementById("c");
     const inputD= document.getElementById("d");
     const btnConfirmer= document.getElementById("btnConfirmer"); 
     const btnRetour= document.getElementById("btnRetour");
     const resultat= document.getElementById("resultat");
	 const formulaire= document.getElementById("formulaire");
	 const zoneResultat= document.getElementById("zoneResultat");
     
     function appliquerAlgorithme (a,b,c,d){
     	const oldA=a, oldB=b, oldC=c,oldD=d;
        
        b=oldA;
        a=oldC;
        c=oldB;
        d=oldD;
        
        let texte="";
       
        texte += `<div class="ligne-resultat">A = ${a}</div>`;
        texte += `<div class="ligne-resultat">B = ${b}</div>`;
        texte += `<div class="ligne-resultat">C = ${c}</div>`;
        texte += `<div class="ligne-resultat">D = ${d}</div>`;
        return texte;
        }
        
     btnConfirmer.addEventListener ("click", () => {
     if (
        inputA.value === "" || inputB.value === "" ||
        inputC.value === "" || inputD.value === ""
      ) { alert("Veuillez remplir les 4 champs.")
       return;
        
      }

      const a = Number(inputA.value);
     

      const b = Number(inputB.value);
      const c = Number(inputC.value);
      const d = Number(inputD.value);
      

      zoneResultat.innerHTML = appliquerAlgorithme(a, b, c, d);
      
      formulaire.style.display = "none";
      

      resultat.style.display = "block";
      
    });

    
    btnRetour.addEventListener("click", () => {
      

      resultat.style.display   = "none";
      
      formulaire.style.display = "block";
      
    });
  </script>

</body>
</html>
      


