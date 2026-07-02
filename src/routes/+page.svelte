<script lang="ts">
function addToEquation(value:string){
    equation+=value;
}
function clear(){
    equation="";
}
function Backs(){

equation=equation.substring(0,equation.length-1);
}
function solve(){
equation=eval(equation);

}
    let equation =$state("");
</script>


<svelte:head>
    <title>آلة حاسبة</title>
</svelte:head>

<div class="flex justify-center items-center min-h-screen bg-slate-100   ">

    <div class="bg-pink-100 hover:bg-white rounded-3xl grid grid-cols-4 shadow-2xl gap-1 p-6 ">
    <div class ="bg-blue-500 rounded-full col-span-4 h-12 flex items-center px-4 mb-4 text-2xl text-white font-semibold" > {equation}
    </div>
    <button onclick={() => addToEquation("/100")} class="bg-slate-50"> <svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
	<path d="M0 0h24v24H0z" fill="none" />
	<path fill="currentColor" d="M7.827 10.635q-1.171 0-1.999-.828t-.828-2q0-1.17.828-1.998t1.999-.828t1.999.828t.828 1.999t-.828 1.999t-1.999.828m-.001-1q.76 0 1.294-.533t.534-1.293t-.533-1.295t-1.293-.533t-1.294.532Q6 7.046 6 7.806t.533 1.295q.532.533 1.293.533M16.192 19q-1.17 0-1.999-.828q-.827-.828-.827-1.999t.827-1.999t2-.828t1.998.828t.828 1.999t-.828 1.999t-1.999.828m1.294-1.532q.533-.533.533-1.294t-.532-1.294t-1.293-.534t-1.295.533q-.533.532-.533 1.293t.532 1.294t1.293.534t1.295-.533M5.88 18.808l-.689-.688L18.14 5.173l.688.689z" />
</svg>
            </button>
 

  <button onclick={ Backs} class="bg-slate-50  "> <svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
	<path d="M0 0h24v24H0z" fill="none" />
	<path fill="currentColor" d="m11.4 16l2.6-2.6l2.6 2.6l1.4-1.4l-2.6-2.6L18 9.4L16.6 8L14 10.6L11.4 8L10 9.4l2.6 2.6l-2.6 2.6zM9 20q-.475 0-.9-.213t-.7-.587L2 12l5.4-7.2q.275-.375.7-.587T9 4h11q.825 0 1.413.587T22 6v12q0 .825-.587 1.413T20 20zm-4.5-8L9 18h11V6H9zm10 0" />
</svg>

 </button>
    <button class="bg-slate-50"> CE</button>
    <button onclick={clear} class ="bg-blue-950 text-white"> C</button>
    <button onclick={() => addToEquation("7")}>7 </button> 
    <button onclick={() => addToEquation("8")}> 8</button>
     <button onclick={() => addToEquation("9")}> 9</button>
      <button onclick={() => addToEquation("-")} class="bg-red-500 text-white "> -</button>
  <button onclick={() => addToEquation("4")}> 4</button>
    <button onclick={() => addToEquation("5")}> 5</button>
    <button onclick={() => addToEquation("6")}> 6</button>
    <button onclick={() => addToEquation("/")} class="bg-blue-500 text-white"><svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
	<path d="M0 0h24v24H0z" fill="none" />
	<path fill="currentColor" d="M5 11h14v2H5zm7.002-7a2 2 0 1 0-.004 4a2 2 0 0 0 .004-4m0 12a2 2 0 1 0-.004 4a2 2 0 0 0 .004-4" />
</svg>
</button>
    <button onclick={() => addToEquation("1")}> 1</button>
     <button onclick={() => addToEquation("2")}> 2</button>
    <button onclick={() => addToEquation("3")}> 3</button>
     <button onclick={() => addToEquation("*")} class="bg-yellow-500 text-white"> <svg xmlns="http://www.w3.org/2000/svg" width="1em" height="1em" viewBox="0 0 24 24">
	<path d="M0 0h24v24H0z" fill="none" />
	<path fill="none" stroke="currentColor" stroke-linecap="round" stroke-linejoin="round" stroke-width="1.5" d="m18 6l-6 6m0 0l-6 6m6-6l6 6m-6-6L6 6" />
</svg>
</button>
     <button onclick={() => addToEquation(".")}> .</button>
     <button onclick={() => addToEquation("0")}> 0</button>
 <button onclick={() => solve()} class="bg-slate-50"> =</button>
     <button onclick={() => addToEquation("+")} class="bg-green-500 text-white"> +</button>




    </div>

</div>

