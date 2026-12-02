# Read-only source excerpts for bounded review

Snapshot cf2b17a8b62283ef07d1683fef8a932f4c3b776b. Exact file hashes in source-manifest.json; excerpt locations below, no runtime/AV claim.

## runtime/profiles/resolver.py:96–149
96: def resolve(layers):
97:     require(isinstance(layers,list) and bool(layers),'explicit profile layers required')
98:     flats = [validate_layer(x) for x in layers]
99:     kinds = [x['kind'] for x in layers]
100:     require(kinds in [
101:         ['studio','channel','format','film'],['studio','channel','format','film','scene'],
102:         ['studio','channel','format','series','film'],['studio','channel','format','series','film','scene']],
103:         'profile hierarchy requires studio, channel, format, optional series, film, optional scene')
104:     channel = layers[1]['id']
105:     require(layers[0]['channel_id'] is None,'studio cannot own channel identity')
106:     require(all(x['channel_id']==channel for x in layers[1:]),'cross-channel profile conflict')
107:     values,origins,locked,records = {},{},{},[]
108:     for layer,flat in zip(layers,flats):
109:         kind=layer['kind']; tag=f"{kind}:{layer['id']}@{layer['version']}"
110:         require(kind!='studio' or all(p.startswith('technical.') for p in flat),'studio must only contain technical values')
111:         if kind in ('channel','format','series','film'):
112:             own='identity.'+kind+'_id'
113:             require(flat.get(own)==layer['id'],'identity must match '+kind+' profile')
114:         used=set()
115:         for path,value in flat.items():
116:             changed = path not in values or value != values[path]
117:             if changed:
118:                 require(not any(beneath(path,lock) for lock in locked),'locked field: '+path)
119:                 if kind=='scene':
120:                     require(not any(beneath(path,p) for p in SCHEMA['scene_protected_prefixes']),'scene protected field: '+path)
121:                 if path in values:
122:                     require(path in layer['overrides'],'explicit override required: '+path)
123:                     used.add(path)
124:                 values[path]=copy.deepcopy(value);origins[path]=tag
125:         require(used==set(layer['overrides']),'unused override declaration')
126:         for lock in layer['locks']:
127:             require(any(beneath(p,lock) for p in values),'lock has no value: '+lock)
128:             locked.setdefault(lock,tag)
129:         for lock in SCHEMA['automatic_locks']:
130:             if any(beneath(p,lock) for p in values):locked.setdefault(lock,tag)
131:         records.append({'id':layer['id'],'kind':kind,'version':layer['version'],'sha256':digest(layer),
132:                         'status':layer['status'],'provenance':copy.deepcopy(layer['provenance'])})
133:     required={p for p in FIELDS if not any(beneath(p,x) for x in SCHEMA['optional_prefixes'])}
134:     require(required<=values.keys(),'incomplete effective profile: '+', '.join(sorted(required-values.keys())))
135:     if 'series' in kinds:
136:         require(all(p in values for p in FIELDS if p.startswith('series.')),'incomplete series canon')
137:     else:require(not any(p.startswith('series.') or p=='identity.series_id' for p in values),'series requires series layer')
138:     low,high,band=(values['audience.'+x] for x in ('min_age','max_age','age_band'))
139:     require(low<=high,'inverted age range')
140:     if channel=='kids-animation':require(band!='adult','kids age band required')
141:     if band!='adult':
142:         band_low,band_high=map(int,band.split('-'))
143:         require(band_low<=low<=high<=band_high,'age interval outside production age band')
144:     else:require(low>=18,'adult age range must begin at 18 or above')
145:     status=next((s for s in ('DRAFT','CANDIDATE') if any(x['status']==s for x in layers)),'APPROVED')
146:     result={'schema_version':1,'resolver_version':'1.0.0','schema_sha256':hashlib.sha256(SCHEMA_PATH.read_bytes()).hexdigest(),
147:             'status':status,'values':expand(values),'origins':origins,'locks':locked,'layers':records}
148:     result['sha256']=digest(result)
149:     return result

## profiles/schemas/creative-profile.json:80–101
80:     "creative.mood": {
81:       "type": "string"
82:     },
83:     "audience.age_band": {
84:       "type": "string",
85:       "enum": [
86:         "adult",
87:         "2-3",
88:         "4-6",
89:         "7-10"
90:       ]
91:     },
92:     "audience.min_age": {
93:       "type": "integer",
94:       "minimum": 0
95:     },
96:     "audience.max_age": {
97:       "type": "integer",
98:       "minimum": 0
99:     },
100:     "animation.intensity": {
101:       "type": "number",

## runtime/characters/layered-rig.mjs:1–39
1: // Controller extracted from retail R5 and office R2. Artwork remains film-owned.
2: // Lengths, defaults and expression amplitudes are explicit, never a channel preset.
3: export function createLayeredRig(THREE,nodes,design){
4:  const {arms,head,eyes,brows,mouth,questioningMouth,legs}=nodes;
5:  for(const key of ['upperLength','foreLength','minReach','maxReach','handOffset','eyeTravel','browAngle','mouthAngle','smileThreshold'])
6:   if(!Number.isFinite(design[key]))throw new Error('rig design requires '+key);
7:  if(design.upperLength<=0||design.foreLength<=0||design.minReach<=0||design.maxReach<design.minReach||
8:     design.maxReach>design.upperLength+design.foreLength||design.minReach<Math.abs(design.upperLength-design.foreLength))
9:   throw new Error('unreachable rig lengths');
10:  if(!design.defaultPose||!arms[-1]||!arms[1]||!head||eyes.length!==2||brows.length!==2||legs.length!==2)
11:   throw new Error('current layered rig requires two arms, eyes, brows and legs');
12:  function arm(side,target){
13:   if(!Array.isArray(target)||target.length!==3||!target.every(Number.isFinite))throw new Error('finite hand target required');
14:   const a=arms[side],A=a.shoulder.clone(),B=new THREE.Vector3(...target),dir=B.clone().sub(A);
15:   const d=Math.min(design.maxReach,Math.max(design.minReach,dir.length()));
16:   // Zero-length direction has no defined elbow; choose authored downward rest.
17:   if(dir.lengthSq()===0)dir.set(0,-1,0);else dir.normalize();
18:   B.copy(A).addScaledVector(dir,d);
19:   const along=(design.upperLength**2-design.foreLength**2+d*d)/(2*d);
20:   const height=Math.sqrt(Math.max(0,design.upperLength**2-along*along));
21:   const bend=new THREE.Vector3(dir.y,-dir.x,0).normalize().multiplyScalar(side*Math.sign(dir.y||1));
22:   const E=A.clone().addScaledVector(dir,along).addScaledVector(bend,height);
23:   for(const [node,from,to] of [[a.upper,A,E],[a.fore,E,B]]){
24:    node.position.copy(from);node.quaternion.setFromUnitVectors(new THREE.Vector3(0,1,0),to.clone().sub(from).normalize());
25:   }
26:   a.hand.position.copy(B);a.hand.position.z+=design.handOffset;return B;
27:  }
28:  function pose(value={}){
29:   const p={...design.defaultPose,...Object.fromEntries(Object.entries(value).filter(([,v])=>v!==undefined))};
30:   for(const k of ['headYaw','headTilt','gaze','concern','smile','stride'])if(!Number.isFinite(p[k]))throw new Error('finite pose '+k);
31:   arm(-1,p.left);arm(1,p.right);head.rotation.set(0,p.headYaw,p.headTilt);
32:   eyes.forEach(e=>e.position.x=p.gaze*design.eyeTravel);
33:   brows[0].rotation.z=-p.concern*design.browAngle;brows[1].rotation.z=p.concern*design.browAngle;
34:   mouth.visible=p.smile>=design.smileThreshold;questioningMouth.visible=!mouth.visible;
35:   mouth.rotation.z=0;questioningMouth.rotation.z=p.concern*design.mouthAngle;
36:   legs[0].rotation.x=p.stride;legs[1].rotation.x=-p.stride;
37:  }
38:  return Object.freeze({arm,pose,anchor(side){return arms[side].hand.getWorldPosition(new THREE.Vector3()).toArray();}});
39: }

## runtime/animation/actions.mjs:1–18
1: import {mix,ramp} from './math.mjs';
2: const need=(ok,message)=>{if(!ok)throw new Error(message);};
3: export function evaluateReach(frame,action){
4:  need(Number.isFinite(frame)&&Number.isInteger(action.start_frame)&&Number.isInteger(action.end_frame)&&action.end_frame>action.start_frame,'action frame interval');
5:  for(const v of [action.from,action.to])need(Array.isArray(v)&&v.length===3&&v.every(Number.isFinite),'action xyz');
6:  return mix(action.from,action.to,ramp(frame,action.start_frame,action.end_frame));
7: }
8: // Transfer events are on the sequence clock, never on the camera shot clock.
9: export function ownerAt(frame,initial,events){
10:  need(Number.isFinite(frame)&&typeof initial==='string'&&initial.length>0,'ownership state');
11:  let owner=initial,previous=-1,atFrame=initial;
12:  for(const event of events){
13:   need(Number.isInteger(event.frame)&&event.frame>=0&&event.frame>previous,'ordered ownership event frames');
14:   need(event.from===owner&&typeof event.to==='string'&&event.to.length>0,'ownership transition');
15:   owner=event.to;previous=event.frame;if(frame>=event.frame)atFrame=owner;
16:  }
17:  return atFrame;
18: }

## runtime/camera/shot.mjs:1–25
1: import {mix,smooth} from '../animation/math.mjs';
2: // Progress semantics remain explicit: office holds its exact last frame, retail
3: // preserves its authored half-open interval (and the film's custom action-clock move).
4: export function shotProgress(frame,shot,lastFrameHold=false){
5:  return smooth((frame-shot.start_frame)/Math.max(1,shot.end_frame-shot.start_frame-(lastFrameHold?1:0)));
6: }
7: export function cameraAt(camera,progress){
8:  return {pos:mix(camera.from,camera.to,progress),target:camera.target?
9:          camera.target.slice():mix(camera.targetFrom,camera.targetTo,progress),fov:camera.fov};
10: }
11: export function applyCamera(ctx,c){
12:  ctx.camera.position.set(...c.pos);ctx.target.set(...c.target);
13:  ctx.camera.fov=c.fov;ctx.camera.updateProjectionMatrix();ctx.camera.lookAt(ctx.target);
14:  ctx.setFocus(...c.target);ctx.fitShadow(ctx.lights,ctx.target);
15: }
16: export function checkCameraSpeed(evaluate,shots,fps,maxSpeed){
17:  if(!Number.isFinite(maxSpeed)||maxSpeed<0)throw new Error('camera speed constraint required');
18:  const violations=[];
19:  for(const shot of shots)for(let f=shot.start_frame+1;f<shot.end_frame;f++){
20:   const a=evaluate(f-1).pos,b=evaluate(f).pos;
21:   const speed=Math.hypot(...a.map((v,i)=>b[i]-v))*fps;
22:   if(!Number.isFinite(speed)||speed>maxSpeed)violations.push({frame:f,speed});
23:  }
24:  return violations; // Composition, occlusion and eyelines require rendered evidence.
25: }

## runtime/assets/registry.mjs:1–39
1: // Stable definitions/instances; film-local assets are not automatically library assets.
2: const clone=v=>JSON.parse(JSON.stringify(v));
3: const frozen=v=>{if(v&&typeof v==='object'){Object.values(v).forEach(frozen);Object.freeze(v);}return v;};
4: const need=(ok,message)=>{if(!ok)throw new Error(message);};
5: export function createRegistry(definitions) {
6:  const assets=new Map(),instances=new Map();
7:  for(const source of definitions){
8:   const d=clone(source);
9:   need(typeof d.id==='string'&&d.id.length>0&&!assets.has(d.id),'duplicate/missing asset id');
10:   need(typeof d.version==='string'&&/^\d+\.\d+\.\d+$/.test(d.version),'asset version required');
11:   need(['character','environment','prop','material','geometry'].includes(d.kind),'asset kind');
12:   need(d.provenance?.source&&/^[0-9a-f]{64}$/.test(d.provenance.sha256),'asset provenance');
13:   need(d.coordinates==='Y_UP_RIGHT_HANDED'&&Number.isFinite(d.scale)&&d.scale>0,'asset coordinates/scale');
14:   need(Array.isArray(d.dependencies)&&Array.isArray(d.variants)&&d.variants.length>0,'asset dependencies/variants');
15:   need(d.material_ref&&d.geometry_ref&&d.compatibility,'asset references/compatibility');
16:   need(d.anchors&&typeof d.anchors==='object'&&!Array.isArray(d.anchors),'asset anchors');
17:   for(const v of Object.values(d.anchors))need(Array.isArray(v)&&v.length===3&&v.every(Number.isFinite),'anchor must be finite xyz');
18:   assets.set(d.id,frozen(d));
19:  }
20:  const visited=new Set(),active=new Set();
21:  function visit(id){
22:   need(assets.has(id),'unknown asset dependency: '+id);need(!active.has(id),'asset dependency cycle');
23:   if(visited.has(id))return;
24:   active.add(id);assets.get(id).dependencies.forEach(visit);active.delete(id);visited.add(id);
25:  }
26:  assets.forEach((_,id)=>visit(id));
27:  return Object.freeze({
28:   definition(id){need(assets.has(id),'unknown asset: '+id);return assets.get(id);},
29:   instantiate(id,instanceId,variant,factory){
30:    need(assets.has(id),'unknown asset: '+id);need(typeof instanceId==='string'&&instanceId.length>0&&!instances.has(instanceId),'duplicate/missing instance');
31:    const d=assets.get(id);need(d.variants.includes(variant),'unknown asset variant');
32:    const object=factory(d,variant);need(object,'factory must return object');
33:    const result=Object.freeze({id:instanceId,assetId:id,version:d.version,variant,object});
34:    instances.set(instanceId,result);return result;
35:   },
36:   instance(id){need(instances.has(id),'unknown instance');return instances.get(id);},
37:   ids(){return [...instances.keys()];}
38:  });
39: }

## runtime/assets/paper.mjs:1–32
1: // Extracted from retail R5 / office R2; construction order preserves texture seeds.
2: export const rect=(w,h)=>[[-w/2,0],[w/2,0],[w/2,h],[-w/2,h]];
3: export const ellipse=(rx,ry,cy=0,n=32)=>Array.from({length:n},(_,i)=>[rx*Math.cos(i/n*Math.PI*2),cy+ry*Math.sin(i/n*Math.PI*2)]);
4: export function createPaperTools({THREE,makeCard,paperTextures,shade},H,settings){
5:  if(!Number.isInteger(settings.seed))throw new Error("explicit paper seed required");
6:  Object.assign(H.paper,paperTextures(H.renderer,settings.texture));
7:  let serial=settings.seed;
8:  function card(parent,pts,color,x=0,y=0,z=0,paint=null,holes=null,back='mirror'){
9:   const o=makeCard(pts,{paper:H.paper,thickness:settings.thickness,edgeWidth:settings.edgeWidth,pxPerUnit:settings.pxPerUnit,seed:serial++,folds:[],contact:null,back,backRes:1,holes,paint:P=>{P.fill(color);if(paint)paint(P);},tone:settings.tone});
10:   for(const m of o.material)m.normalScale?.setScalar(settings.normalScale);
11:   o.position.set(x,y,z);parent.add(o);return o;
12:  }
13:  function panel(parent,w,h,c,x,y,z){return card(parent,rect(w,h),c,x,y,z)}
14:  // Film-local folded side strips connect front/rear sheets instead of leaving a hollow profile.
15:  function foldedSides(parent,outline,front,back,color){
16:   for(let i=0;i<outline.length;i++){
17:    const a=outline[i],b=outline[(i+1)%outline.length];
18:    const up=new THREE.Vector3(b[0]-a[0],b[1]-a[1],0),length=up.length();up.normalize();
19:    const right=new THREE.Vector3(0,0,1),normal=right.clone().cross(up);
20:    const strip=card(parent,rect(front-back,length),color,a[0],a[1],(front+back)/2);
21:    strip.quaternion.setFromRotationMatrix(new THREE.Matrix4().makeBasis(right,up,normal));
22:   }
23:  }
24:  function box(parent,w,h,d,c,x,y,z){
25:   // Five folded paper panels, open bottom, matching the original pilots.
26:   const g=new THREE.Group();g.position.set(x,y,z);parent.add(g);
27:   panel(g,w,h,c,0,0,d/2);panel(g,w,h,shade(c,-.06),0,0,-d/2).rotation.y=Math.PI;
28:   for(const side of [-1,1]){const p=panel(g,d,h,shade(c,-.1),side*w/2,0,0);p.rotation.y=side*Math.PI/2;}
29:   const top=panel(g,w,d,shade(c,.06),0,h,d/2);top.rotation.x=-Math.PI/2;return g;
30:  }
31:  function label(parent,txt,w,h,x,y,z,c=settings.labelColor,ink=settings.labelInk){return card(parent,rect(w,h),c,x,y,z,P=>{P.draw(g=>{g.save();g.scale(1,-1);g.fillStyle=ink;g.font=`600 ${h*.48}px sans-serif`;g.textAlign='center';g.textBaseline='middle';g.fillText(txt,0,-h*.52,w*.9);g.restore()})});}
32:  return {card,panel,foldedSides,box,label};

## runtime/timeline/compiler.py:33–81
33: def compile_timeline(*,source_units,cues,shots,actions,fps=30,sample_rate=48000,
34:                      lead_frames=0,tail_frames=0,total_frames=None,timing='audio'):
35:     need(timing in ('audio','action','mixed'),'timing mode')
36:     need(integer(lead_frames) and integer(tail_frames),'padding frames')
37:     need(integer(fps,1) and integer(sample_rate,1),'clock')
38:     units={}
39:     for u in source_units:
40:         need(isinstance(u.get('id'),str) and u['id'] not in units,'source identity')
41:         need(type(u.get('read')) is bool and isinstance(u.get('text'),str),'explicit source read disposition/text')
42:         units[u['id']]=u
43:     required=[u['id'] for u in source_units if u['read']]
44:     spoken=[];out=[];ids=set();cursor=lead_frames;groups=[]
45:     for original in cues:
46:         c=copy.deepcopy(original)
47:         need(isinstance(c.get('id'),str) and c['id'] not in ids,'cue identity');ids.add(c['id'])
48:         refs=c.get('source_unit_ids')
49:         need(isinstance(refs,list) and refs and all(r in units for r in refs),'cue source references')
50:         need(len(refs)==len(set(refs)) and isinstance(c.get('text'),str) and bool(c['text'].strip()),'cue text/references')
51:         if groups and len(refs)==1 and groups[-1][0]==refs:
52:             groups[-1][1].append(c['text'])
53:         else:
54:             groups.append((refs,[c['text']]))
55:             spoken.extend(refs)
56:         need(integer(c.get('samples'),1),'actual measured audio samples required')
57:         need(isinstance(c.get('audio_sha256'),str) and bool(re.fullmatch('[a-f0-9]{64}',c['audio_sha256'])),'audio snapshot required')
58:         need(integer(c.get('pause_after_frames',0)),'cue pause frames')
59:         start=c.get('start_frame',cursor)
60:         need(integer(start) and start>=cursor,'cue overlap/reorder')
61:         c['start_frame']=start;c['end_frame']=start+sample_frames(c['samples'],sample_rate,fps)
62:         c['start_sample']=frame_samples(start,sample_rate,fps)
63:         cursor=c['end_frame']+c.get('pause_after_frames',0)
64:         out.append(c)
65:     need(len(spoken)==len(set(spoken)) and spoken==[u for u in units if u in spoken] and all(r in spoken for r in required),'source cue order/coverage')
66:     for refs,texts in groups:
67:         need(' '.join(' '.join(texts).split())==' '.join(' '.join(units[r]['text'] for r in refs).split()),'cue text/source mismatch')
68:     if timing=='audio':need(bool(out),'audio-driven timing needs measured cues')
69:     action_end=0;action_ids=set()
70:     for a in actions:
71:         need(isinstance(a.get('id'),str) and a['id'] not in action_ids,'action identity');action_ids.add(a['id'])
72:         need(integer(a.get('start_frame')) and integer(a.get('end_frame'),1) and a['end_frame']>a['start_frame'],'action range')
73:         need(a.get('clock')=='sequence-absolute','action must preserve absolute clock')
74:         action_end=max(action_end,a['end_frame'])
75:     minimum=max(cursor,action_end)+tail_frames
76:     total=minimum if total_frames is None else total_frames
77:     need(integer(total,1) and total>=minimum,'timeline truncates audio/action/padding')
78:     validate_shots(shots,total)
79:     return dict(schema_version=1,timing=timing,fps=fps,sample_rate=sample_rate,total_frames=total,
80:                 total_samples=frame_samples(total,sample_rate,fps),cues=out,shots=copy.deepcopy(shots),
81:                 actions=copy.deepcopy(actions),rounding='ceil rational sample/frame boundaries; no audio stretching')

## runtime/capture/finish.py:13–45
13: def finish(root,capture_dir,timeline,stems,subtitle,binding,inputs,*,title,language='vie'):
14:     root=Path(root).resolve();out=Path(capture_dir);started=time.monotonic()
15:     frozen=json.loads((out/'input-manifest.json').read_text());verify_inputs(root,frozen,binding)
16:     need(frozen['capture']['timeline']==timeline,'post timeline differs from capture')
17:     mh=sha(out/'input-manifest.json');receipts=json.loads((out/'segment-receipts.json').read_text())
18:     verify_segments(out,timeline['shots'],receipts,mh,binding)
19:     verify_browser(json.loads((out/'browser-checks.json').read_text()),mh,binding,frozen['capture']['frames'])
20:     dependencies=list(inputs)+[Path(v) for v in stems.values()]+[Path(subtitle),out/'input-manifest.json',out/'segment-receipts.json',out/'browser-checks.json']
21:     dependencies += [out/(s['id']+'.mp4') for s in timeline['shots']]
22:     post=manifest(root,sorted(set(dependencies)),binding)
23:     post['mix']={'title':title,'language':language,'target_lufs':-18,'peak_dbtp':-1.5,'audio_stretch':False}
24:     save_new(out/'post-input-manifest.json',post)
25:     fps=timeline['fps'];n=timeline['total_frames'];sr=48000
26:     concat=out/'segments.txt'
27:     with concat.open('x') as stream:
28:         for shot in timeline['shots']:stream.write(f"file '{shot['id']}.mp4'\nduration {(shot['end_frame']-shot['start_frame'])/fps:.12f}\n")
29:     clocks=['-video_track_timescale',str(fps*512),'-movie_timescale',str(fps*100)]
30:     run(['ffmpeg','-n','-v','error','-f','concat','-safe','0','-i',str(concat),'-c','copy','-an',*clocks,str(out/'picture.mp4')])
31:     mix_stems(stems,out/'mix.wav',total_samples=frame_samples(n,sr,fps),sample_rate=sr)
32:     loud=run(['ffmpeg','-hide_banner','-i',str(out/'mix.wav'),'-af','loudnorm=I=-18:TP=-1.5:LRA=11:print_format=json','-f','null','-'])
33:     measurement=json.loads(re.findall(r'\{[^{}]+"input_i"[^{}]+\}',loud.stderr.decode(),re.S)[-1])
34:     gain=min(-18-float(measurement['input_i']),-1.5-float(measurement['input_tp']))
35:     import math
36:     if not math.isfinite(gain):raise ValueError('mix has no measurable signal')
37:     run(['ffmpeg','-n','-v','error','-i',str(out/'mix.wav'),'-af',f'volume={gain}dB','-c:a','pcm_s16le',str(out/'master.wav')])
38:     partial=out/'pilot.partial.mp4';final=out/'pilot.mp4'
39:     need(not final.exists(),'delivery already exists')
40:     run(['ffmpeg','-n','-v','error','-i',str(out/'picture.mp4'),'-i',str(out/'master.wav'),'-i',str(subtitle),'-map','0:v:0','-map','1:a:0','-map','2:0','-c:v','copy','-c:a','aac','-b:a','192k','-ar',str(sr),'-ac','2','-c:s','mov_text','-metadata:s:s:0','language='+language,'-metadata','title='+title,*clocks,'-movflags','+faststart',str(partial)])
41:     report=verify_media(partial,timeline,out/'master.wav')
42:     verify_inputs(root,frozen,binding);verify_inputs(root,post,binding)
43:     publish_new(partial,final)
44:     report.update(binding=binding,input_manifest_sha256=mh,post_input_manifest_sha256=sha(out/'post-input-manifest.json'),media=str(final.relative_to(root)),mix_gain_db=gain,mix_measurement=measurement,elapsed_seconds=time.monotonic()-started)
45:     save_new(out/'technical-qa.json',report)

## runtime/audio/production.py:16–35
16: def voice_key(utterance):
17:     required={'text','language','provider','voice_id','model_version','rate','pitch','processing','pronunciation','output'}
18:     if not isinstance(utterance,dict) or set(utterance)!=required:raise ValueError('fully resolved utterance required')
19:     for name in ['text','language','provider','voice_id','model_version']:
20:         if not isinstance(utterance[name],str) or not utterance[name].strip():raise ValueError('missing '+name)
21:     for name in ['rate','pitch']:
22:         if type(utterance[name]) not in (int,float) or not math.isfinite(utterance[name]):raise ValueError('invalid '+name)
23:     if utterance['rate']<=0:raise ValueError('positive rate required')
24:     for name in ['processing','pronunciation','output']:
25:         if not isinstance(utterance[name],dict):raise ValueError('resolved '+name+' required')
26:     return hashlib.sha256(json.dumps(utterance,ensure_ascii=False,sort_keys=True,separators=(',',':'),allow_nan=False).encode()).hexdigest()
27: 
28: def measure_pcm(path,*,channels=None,sample_rate=None):
29:     with wave.open(str(path),'rb') as w:
30:         if w.getcomptype()!='NONE' or w.getsampwidth()!=2:raise ValueError('16-bit uncompressed PCM required')
31:         if channels is not None and channels!=w.getnchannels():raise ValueError('channel count mismatch')
32:         if sample_rate is not None and sample_rate!=w.getframerate():raise ValueError('sample rate mismatch')
33:         samples=w.getnframes();count=len(w.readframes(samples))
34:         if count!=samples*w.getnchannels()*2 or samples<=0:raise ValueError('empty/truncated PCM')
35:         return dict(samples=samples,channels=w.getnchannels(),sample_rate=w.getframerate(),sample_width=2,sha256=sha(path))

## scripts/render_runtime_pilot.py:62–71
62: def main():
63:  ap=argparse.ArgumentParser(description=__doc__)
64:  ap.add_argument('--slug',choices=['validation-retail','nguoi-viet-phan-tiep-theo'],required=True)
65:  ap.add_argument('--revision',required=True);ap.add_argument('--stage',choices=['all','prepare','capture','finish'],default='all')
66:  ap.add_argument('--resume',action='store_true');a=ap.parse_args()
67:  if not re.fullmatch('[A-Za-z0-9][A-Za-z0-9_-]*',a.revision):ap.error('invalid revision')
68:  if a.resume and a.stage!='capture':ap.error('--resume is only for capture after reconciliation')
69:  film=ROOT/'films'/a.slug;old=film/'pilot';new=film/'runtime-pilot';work=new/'media'/a.revision
70:  adapter=load_adapter(new);profile=json.loads((new/'effective-profile.json').read_text());verify_snapshot(profile)
71:  binding=dict(film_id=adapter.FILM_ID,scope=adapter.SCOPE,revision=a.revision,source_sha256=sha(film/'source.txt'),profile_sha256=profile['sha256'])
