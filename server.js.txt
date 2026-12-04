// KHAN SAB CHAT AI - REAL BACKEND
// Upload this folder to Render.com -> New Web Service -> Node
const express = require('express');
const cors = require('cors');
const fs = require('fs');
const app = express();
app.use(cors());
app.use(express.json());
let DB_FILE = './db.json';
function load(){ try{ return JSON.parse(fs.readFileSync(DB_FILE,'utf8')) }catch(e){ return {payments:[], videos:[], users:[]} } }
function save(db){ fs.writeFileSync(DB_FILE, JSON.stringify(db,null,2)) }
app.get('/', (req,res)=>res.send('KHAN SAB CHAT AI Backend LIVE ✅ - SHAMSHER ALI - Easypaisa 03189258751'));
app.get('/api/health', (req,res)=>res.json({ok:true, app:'KHAN SAB CHAT AI', admin:'SHAMSHER ALI', easypaisa:'03189258751', whatsapp:'03189258751', channel:'https://whatsapp.com/channel/0029VbEBKR53mFY7mkMKKY1Q'}));
// User sends payment
app.post('/api/payment', (req,res)=>{
  let db=load();
  let p={id:Date.now().toString(), name:req.body.name||'User', whatsapp:req.body.whatsapp||'', plan:req.body.plan||'Rs 500', amount:req.body.amount||500, tid:req.body.tid||'', status:'PENDING', createdAt:new Date().toISOString()};
  db.payments.push(p); save(db);
  console.log('NEW PAYMENT - Send WhatsApp to SHAMSHER ALI 03189258751:', p);
  res.json({ok:true, message:'Request sent to SHAMSHER ALI. Wait for Approve.', payment:p});
});
// Admin gets all pending
app.get('/api/payments', (req,res)=>{ let db=load(); res.json(db.payments); });
app.get('/api/payments/pending', (req,res)=>{ let db=load(); res.json(db.payments.filter(x=>x.status==='PENDING')); });
// Admin Approve
app.post('/api/approve/:id', (req,res)=>{ let db=load(); let p=db.payments.find(x=>x.id===req.params.id); if(!p) return res.json({ok:false}); p.status='APPROVED'; save(db); res.json({ok:true, payment:p}); });
// Admin Reject
app.post('/api/reject/:id', (req,res)=>{ let db=load(); let p=db.payments.find(x=>x.id===req.params.id); if(!p) return res.json({ok:false}); p.status='REJECTED'; save(db); res.json({ok:true, payment:p}); });
// Check status by TID
app.get('/api/status/:tid', (req,res)=>{ let db=load(); let p=db.payments.find(x=>x.tid===req.params.tid); res.json(p||{status:'NOT_FOUND'}); });
// Video save
app.post('/api/video', (req,res)=>{ let db=load(); let v={id:Date.now().toString(), title:req.body.title||'', prompt:req.body.prompt||'', duration:req.body.duration||'', createdAt:new Date().toISOString()}; db.videos.push(v); save(db); res.json({ok:true, video:v}); });
app.get('/api/videos', (req,res)=>{ let db=load(); res.json(db.videos); });
const PORT = process.env.PORT || 3000;
app.listen(PORT, ()=>console.log('KHAN SAB Backend running on '+PORT));
