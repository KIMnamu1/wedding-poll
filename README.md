# 청첩장 모임 일정표

날짜와 시간대별로 가능한 사람을 모아 볼 수 있는 모바일 투표 달력입니다. 초대 링크로 접속해 이름과 본인 포함 인원(기본 1명)을 입력하고 2027년 2월 1일부터 3월 21일까지 가능한 날짜를 선택하세요. 시와 분을 스크롤한 다음 ‘시간 추가’를 누르고 ‘투표하기’를 눌러 제출하세요. 같은 브라우저에서 기존 응답을 수정하거나 삭제할 수 있습니다. 링크가 있는 사람에게는 이름, 인원과 가능 시간이 공개됩니다. 날짜별 가능 인원과 추천 시간은 일행의 인원을 합산해 계산합니다.

## 직접 호스팅하기

1. 새로운 Google Apps Script 프로젝트에 아래 코드를 붙여 넣습니다. 모임마다 별도 프로젝트를 사용합니다.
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
  if(e.postData.contents.length>8000)return json({error:'요청이 너무 커요.'});
  const p=JSON.parse(e.postData.contents);
  if(typeof p.room!=='string'||digest(p.room)!=='ROOM_SHA256')return json({error:'초대 링크를 확인해 주세요.'});
  const admin=typeof p.admin==='string'&&digest(p.admin)==='ADMIN_SHA256';
  if(typeof p.device!=='string'||!/^[a-f0-9]{32}$/.test(p.device))return json({error:'브라우저를 확인해 주세요.'});
  const me='v_'+digest(p.device);
  if(!lock.tryLock(8000))return json({error:'잠시 뒤 다시 눌러 주세요.'});
  const store=PropertiesService.getScriptProperties(), data=store.getProperties();
  const names=Object.keys(data).filter(k=>k.startsWith('v_'));
  const entries=names.map(k=>Object.assign(JSON.parse(data[k]),{mine:k===me}));
  let fixed=data.fixed||'';
  if(p.action==='fix'&&admin){
    if(p.slot!==''&&(!slotOK(p.slot)||!entries.some(v=>v.slots.includes(p.slot))))return json({error:'시간을 확인해 주세요.'});
    fixed=p.slot;store.setProperty('fixed',fixed);
  }else if(p.action==='save'||p.action==='delete'){
    if(fixed)return json({error:'이미 모임 시간이 확정됐어요.'});
    const i=entries.findIndex(v=>v.mine);
    const previousSize=i>=0?entries[i].size||1:1;
    if(i>=0)entries.splice(i,1);
    if(p.action==='delete'){store.deleteProperty(me)}else{
      const name=typeof p.name==='string'?p.name.trim():'';
      const size=p.size===undefined?previousSize:p.size;
      if(!Number.isInteger(size)||size<1||size>99)return json({error:'인원은 본인 포함 1~99명으로 선택해 주세요.'});
      if(!name||name.length>20||!Array.isArray(p.slots)||!p.slots.length||p.slots.length>120||!p.slots.every(slotOK))return json({error:'이름과 가능 시간을 확인해 주세요. 최대 120개까지 가능해요.'});
      if(entries.some(v=>v.name===name))return json({error:'이미 등록된 이름이에요. 기존 브라우저에서 수정하거나 다른 별명을 써 주세요.'});
      if(entries.length>=150)return json({error:'응답이 가득 찼어요.'});
      const vote={name:name,size:size,slots:Array.from(new Set(p.slots)).sort()};
      store.setProperty(me,JSON.stringify(vote));vote.mine=true;entries.push(vote);
    }
  }else if(p.action!=='read')return json({error:'권한이 없어요.'});
  return json({votes:entries,fixed:fixed,admin:admin});
 }catch(err){return json({error:'저장소 연결 오류입니다. 다시 시도해 주세요.'})}
 finally{if(lock.hasLock())lock.releaseLock()}
}
```

## MIT License

Copyright (c) 2026 Wedding Poll contributors

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.
