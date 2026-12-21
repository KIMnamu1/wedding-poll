# 청첩장 모임 일정표

날짜와 시간대별로 가능한 사람을 모아 볼 수 있는 모바일 투표 달력입니다. 초대 링크로 접속해 이름과 본인 포함 인원(1~4명, 기본 1명)을 입력하고 2027년 2월 1일부터 3월 21일까지 가능한 날짜를 선택하세요. 시와 분을 스크롤한 다음 ‘시간 추가’를 누르고 ‘투표하기’를 눌러 제출하세요. 같은 브라우저에서 기존 응답을 수정하거나 삭제할 수 있습니다. 링크가 있는 사람에게는 이름, 인원과 가능 시간이 공개됩니다. 날짜별 가능 인원과 추천 시간은 일행의 인원을 합산해 계산합니다.

## 그룹별 모임 관리

관리자 링크 하나에서 그룹을 만들고 그룹별 인원, 추천 시간과 확정 일정을 확인합니다. 각 그룹 카드의 ‘친구 링크 복사’로 해당 그룹에만 보낼 주소를 복사합니다. 친구에게는 같은 그룹의 응답만 제공됩니다. 삭제한 그룹은 일반 목록과 친구 링크에서 숨겨지고, 관리자의 ‘삭제한 그룹’에서 복원할 수 있습니다. 응답은 복원할 수 있도록 보관됩니다. 기존 링크와 응답은 ‘기존 모임’으로 보존되며 그룹 이름을 바꿔도 초대 링크는 유지됩니다. 동일한 브라우저에서도 그룹마다 따로 응답할 수 있습니다. 그룹별로 최대 150개 응답, 전체 최대 50개 그룹을 지원합니다.

## 직접 호스팅하기

1. 새로운 Google Apps Script 프로젝트에 아래 코드를 붙여 넣습니다. 하나의 프로젝트에서 여러 그룹을 관리합니다.
2. 초대용과 관리용으로 각각 임의의 16바이트 값을 생성해 32자 소문자 16진 문자열로 표시합니다. 각 문자열의 SHA-256 다이제스트를 소문자 16진수로 변환해 ROOM_SHA256과 ADMIN_SHA256에 넣습니다. 원본 키를 공개 저장소에 올리지 마세요.
3. 소유자 권한으로 실행하고 모든 사용자가 접근 가능한 웹 앱으로 배포합니다. 응답은 스크립트 속성에 저장합니다.
4. index.html의 api 값을 해당 웹 앱의 실행 주소로 교체하고 GitHub Pages에 게시합니다. 게시 주소 뒤에 #초대키를 붙여 공유합니다. 주최자는 #초대키.관리키 형식으로 접속합니다.

## Apps Script 서버 예제

```js
function digest(s) {
  return Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_256,s).map(b=>('0'+(b&255).toString(16)).slice(-2)).join('');
}
function json(x){return ContentService.createTextOutput(JSON.stringify(x)).setMimeType(ContentService.MimeType.JSON)}
function slotOK(s){
  if(typeof s!=='string'||!/^2027-0[23]-\d\dT(?:[01]\d|2[0-3]):[0-5]\d$/.test(s))return false;
  if(s.slice(0,10)>'2027-03-21')return false;
  const d=new Date(s+'+09:00');
  return !isNaN(d.getTime())&&Utilities.formatDate(d,'Asia/Seoul',"yyyy-MM-dd'T'HH:mm")===s;
}
function doPost(e){
 const lock=LockService.getScriptLock();
 try{
  if(!e.postData||e.postData.contents.length>10000)return json({error:'요청이 너무 커요.'});
  const p=JSON.parse(e.postData.contents);
  if(typeof p.device!=='string'||!/^[a-f0-9]{32}$/.test(p.device))return json({error:'브라우저를 확인해 주세요.'});
  if(typeof p.room!=='string'||!/^[a-f0-9]{32}$/.test(p.room))return json({error:'초대 링크를 확인해 주세요.'});
  const root=digest(p.room)==='ROOM_SHA256';
  const admin=root&&typeof p.admin==='string'&&digest(p.admin)==='ADMIN_SHA256';
  if(p.action!=='read'&&!lock.tryLock(8000))return json({error:'잠시 뒤 다시 눌러 주세요.'});
  const store=PropertiesService.getScriptProperties(),data=store.getProperties();
  let groups=[{id:'default',name:data.default_name||'기존 모임',archived:data.default_archived==='true'},...Object.keys(data).filter(k=>k.startsWith('g_')).map(k=>JSON.parse(data[k]))];
  let group=root?groups[0]:groups.find(g=>g.id!=='default'&&g.id===p.room);
  if(!group)return json({error:'초대 링크를 확인해 주세요.'});
  if(p.group&&p.group!==group.id){
   if(!admin)return json({error:'다른 그룹에는 접근할 수 없어요.'});
   group=groups.find(g=>g.id===p.group);
   if(!group)return json({error:'그룹을 찾을 수 없어요.'});
  }
  if(group.archived&&!admin)return json({error:'삭제된 그룹이에요. 모임 주최자에게 새 링크를 요청해 주세요.'});
  if(admin&&group.archived&&!p.group)group=groups.find(g=>!g.archived)||group;
  if(p.action==='createGroup'){
   if(!admin)return json({error:'관리자만 그룹을 만들 수 있어요.'});
   const name=typeof p.name==='string'?p.name.trim():'',id=p.token;
   if(!name||name.length>30||typeof id!=='string'||!/^[a-f0-9]{32}$/.test(id)||id===p.room)return json({error:'그룹 이름을 1~30자로 입력해 주세요.'});
   const existing=groups.find(g=>g.id===id);
   if(existing){group=existing}else{
    if(groups.length>=50)return json({error:'그룹은 최대 50개까지 만들 수 있어요.'});
    if(groups.some(g=>g.name===name))return json({error:'같은 이름의 그룹이 있어요.'});
    group={id:id,name:name};store.setProperty('g_'+digest(id),JSON.stringify(group));groups.push(group);
   }
  }else if(p.action==='renameGroup'){
   if(!admin)return json({error:'관리자만 이름을 바꿀 수 있어요.'});
   const name=typeof p.name==='string'?p.name.trim():'';
   if(!name||name.length>30||groups.some(g=>g.id!==group.id&&g.name===name))return json({error:'중복되지 않는 그룹 이름을 1~30자로 입력해 주세요.'});
   group.name=name;
   store.setProperty(group.id==='default'?'default_name':'g_'+digest(group.id),group.id==='default'?name:JSON.stringify(group));
  }
  if(p.action==='deleteGroup'||p.action==='restoreGroup'){
   if(!admin)return json({error:'관리자만 그룹을 삭제하거나 복원할 수 있어요.'});
   group.archived=p.action==='deleteGroup';
   store.setProperty(group.id==='default'?'default_archived':'g_'+digest(group.id),group.id==='default'?String(group.archived):JSON.stringify(group));
   if(group.archived)group=groups.find(g=>!g.archived)||group;
  }
  const gid=group.id,me='v_'+digest(gid==='default'?p.device:gid+'.'+p.device),fixedKey=gid==='default'?'fixed':'f_'+digest(gid);
  const records=Object.keys(data).filter(k=>k.startsWith('v_')).map(k=>({key:k,vote:JSON.parse(data[k])}));
  let entries=records.filter(r=>(r.vote.group||'default')===gid).map(r=>Object.assign({},r.vote,{mine:r.key===me}));
  let fixed=data[fixedKey]||'';
  if(p.action==='fix'){
   if(!admin)return json({error:'관리자만 일정을 확정할 수 있어요.'});
   if(group.archived)return json({error:'삭제된 그룹은 먼저 복원해 주세요.'});
   if(p.slot!==''&&(!slotOK(p.slot)||!entries.some(v=>v.slots.includes(p.slot))))return json({error:'시간을 확인해 주세요.'});
   fixed=p.slot;store.setProperty(fixedKey,fixed);
  }else if(p.action==='save'||p.action==='delete'){
   if(group.archived)return json({error:'삭제된 그룹은 먼저 복원해 주세요.'});
   if(fixed)return json({error:'이미 이 그룹의 모임 시간이 확정됐어요.'});
   const old=entries.find(v=>v.mine),name=typeof p.name==='string'?p.name.trim():'',size=p.size===undefined?(old&&old.size||1):p.size;
   if(p.action==='save'){
    if(!Number.isInteger(size)||size<1||size>4)return json({error:'인원은 본인 포함 1~4명으로 선택해 주세요.'});
    if(!name||name.length>20||!Array.isArray(p.slots)||!p.slots.length||p.slots.length>120||!p.slots.every(slotOK))return json({error:'이름과 가능 시간을 확인해 주세요. 최대 120개까지 가능해요.'});
    if(entries.some(v=>!v.mine&&v.name===name))return json({error:'이 그룹에 이미 등록된 이름이에요. 다른 별명을 써 주세요.'});
    if(!old&&entries.length>=150)return json({error:'이 그룹의 응답이 가득 찼어요.'});
   }
   entries=entries.filter(v=>!v.mine);
   if(p.action==='delete')store.deleteProperty(me);
   else{const vote={name:name,size:size,slots:Array.from(new Set(p.slots)).sort(),group:gid};store.setProperty(me,JSON.stringify(vote));entries.push(Object.assign({},vote,{mine:true}))}
  }else if(!['read','createGroup','renameGroup','deleteGroup','restoreGroup'].includes(p.action))return json({error:'권한이 없어요.'});
  const result={votes:entries,fixed:fixed,admin:admin,group:{id:gid,name:group.name,archived:!!group.archived}};
  if(admin){
   result.groups=groups.map(g=>{
    const list=g.id===gid?entries:records.filter(r=>(r.vote.group||'default')===g.id).map(r=>Object.assign({},r.vote,{mine:false}));
    const fkey=g.id==='default'?'fixed':'f_'+digest(g.id);
    return {id:g.id,name:g.name,archived:!!g.archived,fixed:g.id===gid?fixed:data[fkey]||'',votes:list};
   });
  }
  return json(result);
 }catch(err){return json({error:'저장소 연결 오류입니다. 다시 시도해 주세요.'})}
 finally{if(lock.hasLock())lock.releaseLock()}
}
```

## MIT License

Copyright (c) 2026 Wedding Poll contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
