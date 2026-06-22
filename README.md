const express=require("express");
const app= express();
const port =3000;
app.use(express.json());
//themlory data base
let practices=[
             {id:1,title:"gym",time:"1 h"},
             {id:2,title:"study",time:"2h"}
]

app.get("/practices", (req, res)=>{
      res.json({message:practices})
})
app.get("/practice/:id", (req, res)=>{
  const id=parseInt(req.params.id);
  if(isNaN(id)){return res.status(400).json({message:"please enter a number"})}
  const practice=practices.find(u=>u.id===id);
  if(!practice){return res.status(400).json({message:"not found"})}
    else{
      res.json({message:practice})
    }

})
app.post("/practices", (req, res)=>{
  const {id,title,time} = req.body
  if(!title || !time){return res.status(400).json({message:"not found"})}
  const newPrcatice={
    id:practices.length+1,
    title:req.body.title,
    time:req.body.time
  }
  practices.push(newPrcatice);
  return res.json({message:practices})
  
})
app.delete("/practices/:id", (req, res)=>{
  const id=parseInt(req.params.id);
  if(isNaN(id)){return res.status(400).json({message: "please enter a number"})}
 const practice=practices.find(u=> u.id===id);
 if(!practice){return res.status(400).json({message:"not found"})}
  practices=practices.filter(u=>u.id!==id)
  return res.json({message:"was deleted",practice})
})
app.listen(port, ()=> {
  console.log("the program is running on port :3000")
})
