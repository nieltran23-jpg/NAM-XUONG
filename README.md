<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1,maximum-scale=1,user-scalable=no">
<title>Nam Xương: Bóng Trên Vách — Demo</title>
<style>
*{box-sizing:border-box}html,body{margin:0;width:100%;height:100%;overflow:hidden;background:#080d16;color:#eee;font-family:system-ui,-apple-system,Segoe UI,sans-serif}
#game{position:fixed;inset:0}canvas{display:block}
#hud{position:fixed;inset:0;pointer-events:none}
.panel{background:linear-gradient(135deg,rgba(9,15,27,.9),rgba(20,29,42,.72));border:1px solid rgba(210,218,230,.2);border-radius:12px;padding:10px 13px;backdrop-filter:blur(5px);box-shadow:0 8px 30px #0005}
#chapter{position:absolute;top:12px;left:12px;max-width:65%;font-size:13px;line-height:1.45}
#objective{position:absolute;top:12px;right:12px;width:min(270px,44%);font-size:12px;text-align:right}
#notice{position:absolute;top:18%;left:50%;transform:translate(-50%,-20px);opacity:0;transition:.35s;font-weight:700;text-align:center;max-width:80%;color:#e6f0ff;letter-spacing:.3px}
#notice.show{opacity:1;transform:translate(-50%,0)}
#dialog{position:absolute;left:50%;bottom:16%;transform:translateX(-50%);width:min(680px,90%);pointer-events:auto;display:none}
#dialog h3{margin:0 0 6px;color:#d8c6a3;font-size:15px}
#dialog p{margin:0 0 12px;line-height:1.5;font-size:14px}
.actions{display:flex;gap:8px;flex-wrap:wrap}
button{font:inherit;color:#f5f5f5;background:#28364a;border:1px solid #71809666;border-radius:9px;padding:9px 12px;cursor:pointer}
button:active{background:#465c78}
#hint{position:absolute;bottom:12px;left:50%;transform:translateX(-50%);font-size:12px;text-align:center;max-width:75%;opacity:.8}
#mobile{position:fixed;inset:0;display:none;pointer-events:none}
#stick{position:absolute;left:20px;bottom:22px;width:118px;height:118px;border-radius:50%;background:#ffffff12;border:1px solid #ffffff40;pointer-events:auto;touch-action:none}
#nub{position:absolute;width:48px;height:48px;left:34px;top:34px;border-radius:50%;background:#dce6f044;border:1px solid #ffffff70}
#buttons{position:absolute;right:18px;bottom:22px;display:flex;gap:10px;align-items:flex-end;pointer-events:auto}
#buttons button{width:66px;height:66px;border-radius:50%;background:#172437c9;touch-action:none;font-size:12px}
#interact{width:76px!important;height:76px!important;background:#66543bc9!important}
#start{position:fixed;inset:0;display:flex;align-items:center;justify-content:center;background:radial-gradient(ellipse at center,#263449 0%,#090d16 75%);z-index:5;padding:22px}
#startbox{width:min(560px,100%);text-align:center}
#start h1{font-family:Georgia,serif;font-size:clamp(26px,6vw,44px);line-height:1.1;color:#e7d8b9;margin:0 0 8px}
#start p{line-height:1.6;color:#c9d1dc;font-size:14px}
#start button{margin-top:8px;padding:12px 22px;background:#6d583d}
#endcard{position:fixed;inset:0;display:none;align-items:center;justify-content:center;background:#050811d9;z-index:4;padding:20px}
#endbox{max-width:550px;text-align:center}
#endbox h2{font-family:Georgia,serif;color:#e4d3b2}
@media (pointer:coarse){#mobile{display:block}#hint{bottom:150px}}
</style>
</head>
<body>
<div id="game"></div>
<div id="hud">
 <div id="chapter" class="panel">NAM XƯƠNG · DEMO</div>
 <div id="objective" class="panel">Mục tiêu: Khám phá căn nhà</div>
 <div id="notice" class="panel">KÝ ỨC ĐÃ ĐƯỢC ĐÁNH THỨC</div>
 <div id="dialog" class="panel"><h3 id="speaker"></h3><p id="line"></p><div class="actions" id="choices"></div></div>
 <div id="hint">WASD / phím mũi tên: di chuyển · Chuột: nhìn · E: tương tác · F: soi đèn</div>
</div>
<div id="mobile">
 <div id="stick"><div id="nub"></div></div>
 <div id="buttons"><button id="light">ĐÈN<br>F</button><button id="interact">TƯƠNG<br>TÁC</button></div>
</div>
<div id="start"><div id="startbox">
 <h1>Nam Xương:<br>Bóng Trên Vách</h1>
 <p>Game phiêu lưu điều tra · kinh dị dân gian · kỳ ảo<br>Demo nhẹ chạy trên trình duyệt (WebGL)</p>
 <p>Bạn là Phan Lang. Một bóng người xuất hiện trên vách nhà hoang mỗi đêm. Hãy tìm những mảnh ký ức, lắng nghe câu chuyện và quyết định điều gì còn có thể được cứu vãn.</p>
 <button id="startbtn">BẮT ĐẦU HÀNH TRÌNH</button>
 <p style="font-size:11px">Khuyến nghị xoay ngang màn hình. PC: WASD + chuột. Điện thoại: joystick + nút tương tác.</p>
 </div></div>
<div id="endcard"><div id="endbox" class="panel"><h2 id="endingtitle"></h2><p id="endingtext"></p><button onclick="location.reload()">CHƠI LẠI</button></div></div>
<script src="https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.min.js"></script>
<script>
(()=> {
const root=document.getElementById('game'), notice=document.getElementById('notice'), dialog=document.getElementById('dialog');
let scene,camera,renderer,player,clock,keys={},yaw=0,pitch=0,locked=false,started=false,flash=true;
let chapter=1,found=new Set(),totalFound=new Set(),talked=false,choiceTrust=0,interaction=null,endingDone=false;
const targets=[], walls=[];
const chapters=[
 {name:'CHƯƠNG I · LỜI NGUYỀN CHIẾC BÓNG',goal:'Soi đèn và tìm 3 ký ức trong căn nhà.'},
 {name:'CHƯƠNG II · BI KỊCH BẾN HOÀNG GIANG',goal:'Đối thoại và tìm bằng chứng bên bến sông.'},
 {name:'CHƯƠNG III · HÀNH TRÌNH THỦY CUNG',goal:'Theo hoa vàng, vượt qua 3 bóng ma tâm lý.'}
];
function announce(t){notice.textContent=t;notice.classList.add('show');setTimeout(()=>notice.classList.remove('show'),2600)}
function setHUD(){document.getElementById('chapter').textContent=chapters[chapter-1].name;document.getElementById('objective').textContent='Mục tiêu: '+chapters[chapter-1].goal}
function mat(color,rough=.8,emissive=0){return new THREE.MeshStandardMaterial({color,roughness:rough,emissive:emissive?color:0,emissiveIntensity:emissive})}
function box(x,y,z,sx,sy,sz,m){let o=new THREE.Mesh(new THREE.BoxGeometry(sx,sy,sz),m);o.position.set(x,y,z);scene.add(o);return o}
function sphere(x,y,z,r,m){let o=new THREE.Mesh(new THREE.SphereGeometry(r,12,10),m);o.position.set(x,y,z);scene.add(o);return o}
function plane(x,y,z,w,h,m,rot=0){let o=new THREE.Mesh(new THREE.PlaneGeometry(w,h),m);o.position.set(x,y,z);o.rotation.y=rot;scene.add(o);return o}
function addTarget(obj,id,label,action){obj.userData={target:true,id,label,action};targets.push(obj);return obj}
function build(){
 scene=new THREE.Scene();scene.background=new THREE.Color(chapter===3?0x061c28:0x080d16);scene.fog=new THREE.Fog(chapter===3?0x061c28:0x080d16,8,30);
 camera=new THREE.PerspectiveCamera(70,innerWidth/innerHeight,.1,80);
 renderer=new THREE.WebGLRenderer({antialias:true,alpha:false});renderer.setPixelRatio(Math.min(devicePixelRatio,1.5));renderer.setSize(innerWidth,innerHeight);renderer.shadowMap.enabled=true;renderer.shadowMap.type=THREE.PCFSoftShadowMap;root.innerHTML='';root.appendChild(renderer.domElement);
 scene.add(new THREE.HemisphereLight(0x9eabc5,0x16101a,chapter===3?1.2:.65));
 let moon=new THREE.DirectionalLight(0x9bb8dc,1.1);moon.position.set(-4,8,5);moon.castShadow=true;scene.add(moon);
 let lamp=new THREE.PointLight(0xffbd70,flash?2.1:.1,7);lamp.position.set(0,1.5,0);camera.add(lamp);scene.add(camera);
 player=new THREE.Group();scene.add(player);player.position.set(0,0,4);
 // low-poly player silhouette
 let body=new THREE.Mesh(new THREE.CapsuleGeometry(.28,.7,3,6),mat(0x384252));body.position.y=.8;player.add(body);
 let head=sphere(0,1.48,0,.22,mat(0xb9a18a));player.add(head);
 let hood=new THREE.Mesh(new THREE.SphereGeometry(.25,8,6,0,Math.PI*2,0,Math.PI*.6),mat(0x202a38));hood.position.y=1.55;player.add(hood);
 // floor and scene props
 let floorMat=mat(chapter===3?0x15333a:0x22252b);let floor=new THREE.Mesh(new THREE.PlaneGeometry(32,32),floorMat);floor.rotation.x=-Math.PI/2;floor.position.y=0;floor.receiveShadow=true;scene.add(floor);
 if(chapter===1) buildHouse(); else if(chapter===2) buildRiver(); else buildPalace();
 camera.position.set(0,1.55,0);player.add(camera);camera.rotation.order='YXZ';
}
function buildHouse(){
 let stone=mat(0x34333a),wood=mat(0x4c3325),dark=mat(0x151820),paper=mat(0x9b8c70);
 // room walls, open front
 box(0,2,-7,14,4, .35,stone);box(-7,2,0,.35,4,14,stone);box(7,2,0,.35,4,14,stone);
 box(0,2,7,4,4,.35,stone);box(5.5,2,7,3,4,.35,stone);
 for(let i=-5;i<=5;i+=2.5){box(i,3.9,-3,.18,.18,8,wood);box(i,3.9,3,.18,.18,8,wood)}
 box(-2,.45,-2,2.2,.8,1.3,wood);box(2,.35,-4,1.4,.7,1,wood);
 // wall shadow shape
 let shadow=sphere(1.8,2.1,-6.78,.75, new THREE.MeshBasicMaterial({color:0x07080b,transparent:true,opacity:.9}));shadow.scale.set(.75,1.5,.12);
 // lantern
 let glow=new THREE.PointLight(0xffa64b,1.5,5);glow.position.set(-2,1.8,-2);scene.add(glow);sphere(-2,1.8,-2,.12,mat(0xffb45e,.3,1));
 addTarget(box(-2,1.2,-2,1,.1,.7,wood),'lamp','Đèn dầu',()=>{flash=!flash;announce(flash?'Ánh đèn dầu bừng sáng.':'Đèn dầu được che lại.');});
 const items=[
  [2,1,-3,'toy','Đồ chơi của bé Đản', 'Một món đồ chơi nhỏ. Vũ Nương từng dùng bóng mình để dỗ con mỗi tối.'],
  [-4,1,-4,'letter','Mảnh thư cũ','Nét chữ nhòe kể về những ngày chờ chồng nơi biên ải.'],
  [4,1,1,'mirror','Tấm gương nứt','Trong gương, chiếc bóng đứng sau lưng bạn… nhưng quay lại thì không có ai.']
 ];
 items.forEach(([x,y,z,id,label,desc])=>{let o=sphere(x,y,z,.28,mat(id==='mirror'?0x8c9ca8:0x8c6946));addTarget(o,id,label,()=>collect(id,label,desc))});
}
function buildRiver(){
 let water=new THREE.Mesh(new THREE.PlaneGeometry(26,16),new THREE.MeshStandardMaterial({color:0x173e52,roughness:.25,metalness:.25,transparent:true,opacity:.85}));water.rotation.x=-Math.PI/2;water.position.set(0,.05,-5);scene.add(water);
 for(let i=0;i<10;i++){let reed=box(-6+i*1.3,.7,-2+Math.sin(i)*1.2,.08,1.4,.08,mat(0x455744));}
 box(0,.2,1,10,.3,3,mat(0x514332)); // bank
 let ghost=sphere(0,1.6,-4,.5,new THREE.MeshBasicMaterial({color:0xcbd9e7,transparent:true,opacity:.18}));ghost.scale.set(.7,1.8,.4);
 addTarget(sphere(-2,1,-1,.25,mat(0xd8b85b,.4,1)),'flower','Chiếc hoa vàng',()=>collect('flower','Chiếc hoa vàng','Cánh hoa vàng ấm lên trong tay. Một làn nước xanh mở ra lối đi xuống Thủy Cung.'));
 addTarget(box(2,1,-1,.5,.7,.08,mat(0x715b49)),'evidence','Dấu chân bên bờ',()=>collect('evidence','Dấu chân bên bờ','Dấu chân của Trương Sinh dừng sát mép nước. Bên cạnh là mảnh vải của bé Đản.'));
 addTarget(sphere(4,1,-3,.3,mat(0x7a8da3)),'voice','Tiếng gọi trong sương',()=>collect('voice','Tiếng gọi trong sương','“Thiếp vốn chẳng có lòng…”. Giọng nói tan vào tiếng nước.'));
}
function buildPalace(){
 let coral=mat(0x27505b),gold=mat(0x9c8353),black=mat(0x07141d);
 for(let i=0;i<8;i++){let a=i*Math.PI/4;let x=Math.cos(a)*5,z=-4+Math.sin(a)*5;box(x,2,z,.45,4,.45,coral);sphere(x,4.1,z,.35,gold)}
 box(0,.25,-4,8,.5,8,coral);box(0,4,-4,8,.3,8,gold);
 // portals and ethereal lights
 for(let i=0;i<3;i++){let x=(i-1)*3;let ring=new THREE.Mesh(new THREE.TorusGeometry(.8,.08,8,24),mat([0x8a8bb7,0x4b9c9c,0xa78c62][i],.3,1));ring.position.set(x,1.5,-4);scene.add(ring);
 let g=sphere(x,1.5,-4,.5,new THREE.MeshBasicMaterial({color:0x93d5df,transparent:true,opacity:.13}));addTarget(ring,'spirit'+i,['Nghi kỵ','Định kiến','Nỗi oan'][i],()=>collect('spirit'+i,['Nghi kỵ','Định kiến','Nỗi oan'][i],'Bóng ma tan thành những hạt sáng. Bạn đã trả lại một phần ký ức cho Vũ Nương.'))}
 addTarget(sphere(0,1.2,-1,.35,gold),'vu','Vũ Nương',()=>finalChoice());
}
function collect(id,label,desc){
 if(id==='lamp'){return}
 if(found.has(id)){announce('Kỷ vật này đã được ghi nhớ.');return}
 if(!flash && chapter===1){announce('Cần bật đèn dầu (F) để nhìn rõ ký ức.');return}
 found.add(id);totalFound.add(id);announce('KÝ ỨC ĐƯỢC ĐÁNH THỨC · '+label);
 showDialog(label,desc,[{text:'Ghi nhớ',fn:()=>closeDialog()}]);
 if(chapter===1&&['toy','letter','mirror'].every(x=>found.has(x)))advance();
 if(chapter===2&&['flower','evidence','voice'].every(x=>found.has(x)))advance();
 if(chapter===3&&['spirit0','spirit1','spirit2'].every(x=>found.has(x))) {announce('Ba bóng ma đã được hóa giải.');setTimeout(finalChoice,1800)}
}
function showDialog(s,t,opts){document.getElementById('speaker').textContent=s;document.getElementById('line').textContent=t;let c=document.getElementById('choices');c.innerHTML='';opts.forEach(o=>{let b=document.createElement('button');b.textContent=o.text;b.onclick=o.fn;c.appendChild(b)});dialog.style.display='block'}
function closeDialog(){dialog.style.display='none'}
function advance(){
 if(chapter>=3)return;
 showDialog('KÝ ỨC KHÉP LẠI','Không khí chợt lạnh. Một vệt sáng hình bàn tay hiện lên, rồi cánh cửa phía trước mở ra.',[{text:'Bước sang chương tiếp',fn:()=>{closeDialog();chapter++;found.clear();talked=false;player.position.set(0,0,4);yaw=0;build();setHUD();announce('CHƯƠNG MỚI · '+chapters[chapter-1].name)}}]);
}
function chapterTwoStart(){showDialog('Trương Sinh','“Ta đã nghe lời con trẻ mà nghi ngờ nàng. Nhưng những gì ta thấy… có thật không?”',[{text:'Tìm bằng chứng trước khi kết tội',fn:()=>{choiceTrust++;closeDialog();announce('Bạn chọn lắng nghe thay vì vội phán xét.')}},{text:'Đối chất ngay',fn:()=>{choiceTrust--;closeDialog();announce('Sự nghi kỵ khiến bóng tối dày thêm.')}}])}
function finalChoice(){
 if(endingDone)return;endingDone=true;
 let opts=[];
 if(totalFound.size>=6&&choiceTrust>=1)opts.push({text:'Đánh đổi ký ức để mở lối đoàn tụ',fn:()=>endGame('Kết thúc ẩn · Duyên còn lại','Những kỷ vật cùng lòng tin đã mở ra một nhánh định mệnh khác. Vũ Nương trở về bên bờ sông, không phải như một cái bóng, mà như người được lắng nghe.')});
 opts.push({text:'Lập đàn giải oan',fn:()=>endGame('Kết thúc nguyên tác · Bóng trong sương','Vũ Nương hiện về giữa làn sương, minh oan cho mình và tha thứ cho Trương Sinh. Nàng vẫn ở lại Thủy Cung; chiếc bóng trên vách cuối cùng cũng biến mất.')});
 opts.push({text:'Để dòng sông tự kể phần còn lại',fn:()=>endGame('Kết thúc mở · Dòng nước nhớ','Hoa vàng trôi ngược dòng. Trên vách nhà, bóng người không còn là lời buộc tội mà trở thành câu hỏi: liệu người sống đã thực sự hiểu người đã khuất?')});
 showDialog('Vũ Nương','“Nếu chàng tin thiếp từ đầu, liệu nỗi oan này có còn?” Hãy lựa chọn điều bạn muốn gửi lại cho Nam Xương.',opts)
}
function endGame(title,text){closeDialog();document.getElementById('endingtitle').textContent=title;document.getElementById('endingtext').textContent=text;document.getElementById('endcard').style.display='flex';announce('DEMO HOÀN THÀNH')}
function startChapter(){
 if(chapter===2)chapterTwoStart();
}
function nearest(){
 let best=null,dist=2.5;
 const dir=new THREE.Vector3(0,0,-1).applyQuaternion(camera.quaternion);
 targets.forEach(o=>{if(!o.parent)return;let p=o.getWorldPosition(new THREE.Vector3()),d=p.distanceTo(camera.getWorldPosition(new THREE.Vector3()));let v=p.sub(camera.getWorldPosition(new THREE.Vector3())).normalize();if(d<dist&&v.dot(dir)>.35){dist=d;best=o}});
 return best;
}
function interact(){
 if(dialog.style.display==='block')return;
 let t=nearest();if(!t){announce('Không có gì để tương tác gần đây.');return}
 if(chapter===2&&!talked){talked=true;chapterTwoStart();return}
 t.userData.action();
 if(chapter===1&&found.size===3){/* chapter advance handled */}
}
document.getElementById('interact').onclick=interact;
document.getElementById('light').onclick=()=>{flash=!flash;announce(flash?'Đèn dầu được thắp sáng.':'Bạn che ánh đèn.')};
document.getElementById('startbtn').onclick=()=>{
 document.getElementById('start').style.display='none';started=true;build();setHUD();announce('Tìm những ký ức đang ẩn trong bóng tối.');
 if(renderer.domElement.requestPointerLock&&matchMedia('(pointer:fine)').matches)renderer.domElement.requestPointerLock();
 animate();
};
document.addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;if(e.key.toLowerCase()==='e')interact();if(e.key.toLowerCase()==='f'){flash=!flash;announce(flash?'Đèn dầu bừng sáng.':'Ánh đèn bị che lại.')}});
document.addEventListener('keyup',e=>keys[e.key.toLowerCase()]=false);
document.addEventListener('mousemove',e=>{if(document.pointerLockElement===renderer?.domElement){yaw-=e.movementX*.002;pitch-=e.movementY*.002;pitch=Math.max(-1.2,Math.min(1.2,pitch));}});
let stick=document.getElementById('stick'),nub=document.getElementById('nub'),joy={x:0,y:0};
stick.addEventListener('pointerdown',e=>{stick.setPointerCapture(e.pointerId);moveJoy(e)});
stick.addEventListener('pointermove',e=>{if(e.buttons)moveJoy(e)});
stick.addEventListener('pointerup',()=>{joy={x:0,y:0};nub.style.transform='translate(0,0)'});
function moveJoy(e){let r=stick.getBoundingClientRect(),dx=e.clientX-(r.left+r.width/2),dy=e.clientY-(r.top+r.height/2),len=Math.hypot(dx,dy),max=36;if(len>max){dx=dx/len*max;dy=dy/len*max}joy={x:dx/max,y:dy/max};nub.style.transform=`translate(${dx}px,${dy}px)`}
let touchX=null;rendererTouchSetup();
function rendererTouchSetup(){document.addEventListener('touchstart',e=>{if(e.target.closest('#mobile')||e.target.closest('button')||dialog.style.display==='block')return;touchX=e.touches[0].clientX},{passive:true});document.addEventListener('touchmove',e=>{if(touchX===null||e.target.closest('#mobile'))return;let x=e.touches[0].clientX;yaw-=(x-touchX)*.004;touchX=x},{passive:true});document.addEventListener('touchend',()=>touchX=null)}
function animate(){
 if(!started)return;requestAnimationFrame(animate);let dt=Math.min(clock?.getDelta()||.016,.05);
 if(!clock)clock=new THREE.Clock();
 camera.rotation.set(pitch,yaw,0);
 let forward=(keys.w||keys.arrowup?1:0)-(keys.s||keys.arrowdown?1:0)-joy.y;
 let side=(keys.d||keys.arrowright?1:0)-(keys.a||keys.arrowleft?1:0)+joy.x;
 let speed=3.1*dt;player.position.x+=Math.sin(yaw)*forward*speed+Math.cos(yaw)*side*speed;player.position.z+=-Math.cos(yaw)*forward*speed+Math.sin(yaw)*side*speed;
 player.position.x=Math.max(-6,Math.min(6,player.position.x));player.position.z=Math.max(-6,Math.min(6,player.position.z));
 let lamp=camera.children.find(o=>o.isPointLight);if(lamp)lamp.intensity=flash?2.1:.08;
 // gently bob spectral objects
 scene.traverse(o=>{if(o.userData.target&&o.geometry&&o.geometry.type==='SphereGeometry')o.position.y+=Math.sin(performance.now()*.001+o.position.x)*.0008});
 renderer.render(scene,camera);
}
window.addEventListener('resize',()=>{if(camera&&renderer){camera.aspect=innerWidth/innerHeight;camera.updateProjectionMatrix();renderer.setSize(innerWidth,innerHeight)}});
})();
</script>
</body></html>