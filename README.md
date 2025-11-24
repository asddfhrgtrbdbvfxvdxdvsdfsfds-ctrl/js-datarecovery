# js-datarecovery

const honapNevek = [
    "Január", "Február", "Március", "Április",
    "Május", "Június", "Július", "Augusztus", 
    "Szeptember", "Október", "November", "December"
]

let ma = new Date();

let emlekezteto = {}

let valaszkulcs = null;

function naptarRajzol() {
    const container = document.getElementById("honapok");

    container.textContent = "";

    for(let i = 0;i < honapNevek.length;i++) {
        let honapDiv = document.createElement("div");
        honapDiv.className = honapNevek[i]
        honapDiv.style.display = "flex";
        honapDiv.style.flexWrap = "wrap";
        honapDiv.style.alignItems = "center";
        honapDiv.style.justifyContent = "center";
        honapDiv.style.border = "1px solid salmon";

        let title = document.createElement("h3");
        title.textContent = honapNevek[i]+": ";
        honapDiv.appendChild(title)

        let napokszama = new Date(ma.getFullYear(), i + 1, 0).getDate();

        for(let j = 1; j <= napokszama; j++) {
            let napElem = document.createElement("span");
            napElem.style.cursor = "pointer";
            napElem.style.padding = "3px";
            napElem.textContent = j + " ";

            let kulcs = (i + 1) + "-" + j;

            if(emlekezteto[kulcs]) {
                napElem.style.backgroundColor = "black";
                napElem.style.color = "white"
            }

            napElem.onclick = function (){
                kijeloltNap(i,j)
            }

            honapDiv.appendChild(napElem);

        }


        container.appendChild(honapDiv);

    }

    emlekeztetokKirajzol();

}

naptarRajzol();

function kijeloltNap(honapIndex,nap) {
    valaszkulcs= honapIndex+1 +"-"+ nap

    document.getElementById("kivalasztott").textContent = honapNevek[honapIndex] + " " + nap;
    console.log("A kijelölt nap: " + honapNevek[honapIndex] + " " + nap);
}

function emlekeztetoHozzaad() {
    if(!valaszkulcs) {
        alert("Előbb válaszon ki egy napot");
        return;
    }

    let szoveg = document.getElementById("emlekeztetto").value;

    if(szoveg === ""){
        alert("Írd be mire emlékeztesünk");
        return;
    }

    emlekezteto[valaszkulcs] = szoveg;

    console.log("Emlekezteto hozzaadva: " + valaszkulcs + " " + szoveg);
    document.getElementById("emlekeztetto").value = "";

    naptarRajzol();
}

function emlekeztetokKirajzol() {
    const bej = document.getElementById("Bejegyzesek");
    bej.textContent = "";

    for(let kulcs in emlekezteto) {
        let p = document.createElement("p");
        p.textContent = kulcs + " : " + emlekezteto[kulcs];
        bej.appendChild(p);
    }

    console.log("emlekezteto ujraírva")
}

setInterval(function() {
    let honap = ma.getMonth();
    let nap = ma.getDate();
    let kulcs = honap + "-" + nap;

    if(emlekezteto[kulcs]) {
        alert("Emlekezteto mára: " + emlekezteto[kulcs]);
        console.log("A napi emlekezteto: " + kulcs + emlekezteto[kulcs]);
    }
    console.log(emlekezteto[kulcs])

}, 5000);
