
// نقاط الأولاد — مخزن مزامنة مخصص على Google Drive (ينشر مرة واحدة بحساب الأب).
// كل الطلبات POST بجسم JSON. أي إجراء (ما عدا الاقتران بكود لمرة واحدة) يتطلب توكن جهاز مقترن.
var P = PropertiesService.getScriptProperties();

function uid() { return Date.now().toString(36) + Math.random().toString(36).slice(2, 10); }
function hash(s) {
  var d = Utilities.computeDigest(Utilities.DigestAlgorithm.SHA_256, 'kayan-kids:' + s);
    return d.map(function (b) { var v = (b < 0 ? b + 256 : b).toString(16); return v.length === 1 ? '0' + v : v; }).join('');
    }
    function devices() { try { return JSON.parse(P.getProperty('DEVICES') || '[]'); } catch (e) { return []; } }
    function saveDevices(d) { P.setProperty('DEVICES', JSON.stringify(d)); }
    function codes() { try { return JSON.parse(P.getProperty('CODES') || '[]'); } catch (e) { return []; } }
    function saveCodes(c) { P.setProperty('CODES', JSON.stringify(c)); }
    function devOf(token) {
      if (!token) return null;
        var th = hash(String(token));
          var ds = devices();
            for (var i = 0; i < ds.length; i++) if (ds[i].th === th) return ds[i];
              return null;
              }
              function pubDev(d) { return { id: d.id, label: d.label, admin: !!d.admin }; }
              function readStore() {
                var f = DriveApp.getFileById(P.getProperty('FILE_ID'));
                  try { return JSON.parse(f.getBlob().getDataAsString()); } catch (e) { return { kids: null, deletedIds: [], serverTs: 0 }; }
                  }
                  function writeStore(s) {
                    DriveApp.getFileById(P.getProperty('FILE_ID')).setContent(JSON.stringify(s));
                    }
                    var EMPTY_KIDS = { kids: [], fixed: [], rules: [], rewards: [], levels: {}, log: [], weeks: [] };
                    function stateRes(st) {
                      var k = st.kids || EMPTY_KIDS;
                        return { ok: true, state: { kids: k.kids, fixed: k.fixed, rules: k.rules, rewards: k.rewards, levels: k.levels, log: k.log, weeks: k.weeks, deletedIds: st.deletedIds || [] }, devices: devices().map(pubDev), serverTs: st.serverTs || 0 };
                        }
                        function out(o) { return ContentService.createTextOutput(JSON.stringify(o)).setMimeType(ContentService.MimeType.JSON); }

                        // شغّلها مرة واحدة من المحرر بعد النشر (أو قبله) — تنشئ ملف المخزن وكود الاقتران الأول للأب.
                        function setup() {
                          var f = DriveApp.createFile('kayan-kids-store.json', JSON.stringify({ kids: null, deletedIds: [], serverTs: 0 }));
                            P.setProperty('FILE_ID', f.getId());
                              P.setProperty('DEVICES', '[]');
                                var code = String(Math.floor(100000 + Math.random() * 900000));
                                  P.setProperty('CODES', JSON.stringify([{ code: code, admin: true, exp: Date.now() + 7 * 86400000 }]));
                                    Logger.log('BOOTSTRAP CODE: ' + code);
                                    }

                                    function doGet() { return out({ ok: false, error: 'postonly' }); }

                                    function doPost(e) {
                                      var b;
                                        try { b = JSON.parse(e.postData.contents); } catch (x) { return out({ ok: false, error: 'badreq' }); }
                                          try {
                                              if (b.action === 'pair') {
                                                    var cs = codes(), now = Date.now(), ci = -1;
                                                          for (var i = 0; i < cs.length; i++) if (cs[i].code === String(b.code || '') && cs[i].exp > now) { ci = i; break; }
                                                                if (ci < 0) return out({ ok: false, error: 'badcode' });
                                                                      var c = cs.splice(ci, 1)[0]; saveCodes(cs);
                                                                            var token = uid() + uid();
                                                                                  var d = { id: uid(), th: hash(token), label: String(b.label || '').slice(0, 40) || 'جهاز', admin: !!c.admin };
                                                                                        var ds = devices(); ds.push(d); saveDevices(ds);
                                                                                              var r = stateRes(readStore()); r.token = token; r.id = d.id; r.label = d.label; r.admin = d.admin;
                                                                                                    return out(r);
                                                                                                        }
                                                                                                            var dev = devOf(b.token);
                                                                                                                if (!dev) return out({ ok: false, error: 'revoked' });

                                                                                                                    if (b.action === 'state') return out(stateRes(readStore()));

                                                                                                                        if (b.action === 'poll') {
                                                                                                                              var st = readStore();
                                                                                                                                    var k = st.kids || EMPTY_KIDS;
                                                                                                                                          var since = Number(b.since) || 0;
                                                                                                                                                var items = (k.log || []).filter(function (l) { return (Number(l.ts) || 0) > since && l.by && l.by !== dev.label && (st.deletedIds || []).indexOf(l.i) < 0; })
                                                                                                                                                        .slice(-10).map(function (l) {
                                                                                                                                                                  var kn = '';
                                                                                                                                                                            for (var j = 0; j < (k.kids || []).length; j++) if (k.kids[j].id === l.kid) kn = k.kids[j].n;
                                                                                                                                                                                      return { by: l.by, kid: kn, label: l.label, a: l.a };
                                                                                                                                                                                              });
                                                                                                                                                                                                    return out({ ok: true, ts: st.serverTs || 0, items: items });
                                                                                                                                                                                                        }

                                                                                                                                                                                                            if (b.action === 'devices') return out({ ok: true, devices: devices().map(pubDev) });

                                                                                                                                                                                                                if (b.action === 'gencode') {
                                                                                                                                                                                                                      if (!dev.admin) return out({ ok: false, error: 'notadmin' });
                                                                                                                                                                                                                            var code2 = String(Math.floor(100000 + Math.random() * 900000));
                                                                                                                                                                                                                                  var cs2 = codes(); cs2.push({ code: code2, admin: false, exp: Date.now() + 86400000 }); saveCodes(cs2);
                                                                                                                                                                                                                                        return out({ ok: true, code: code2 });
                                                                                                                                                                                                                                            }

                                                                                                                                                                                                                                                if (b.action === 'revoke') {
                                                                                                                                                                                                                                                      if (!dev.admin) return out({ ok: false, error: 'notadmin' });
                                                                                                                                                                                                                                                            saveDevices(devices().filter(function (x) { return x.id !== b.id; }));
                                                                                                                                                                                                                                                                  return out({ ok: true, devices: devices().map(pubDev) });
                                                                                                                                                                                                                                                                      }

                                                                                                                                                                                                                                                                          if (b.action === 'rename') {
                                                                                                                                                                                                                                                                                if (!dev.admin) return out({ ok: false, error: 'notadmin' });
                                                                                                                                                                                                                                                                                      var ds2 = devices();
                                                                                                                                                                                                                                                                                            for (var m = 0; m < ds2.length; m++) if (ds2[m].id === b.id) ds2[m].label = String(b.label || '').slice(0, 40) || ds2[m].label;
                                                                                                                                                                                                                                                                                                  saveDevices(ds2);
                                                                                                                                                                                                                                                                                                        return out({ ok: true, devices: ds2.map(pubDev) });
                                                                                                                                                                                                                                                                                                            }

                                                                                                                                                                                                                                                                                                                if (b.action === 'push') {
                                                                                                                                                                                                                                                                                                                      var lock = LockService.getScriptLock();
                                                                                                                                                                                                                                                                                                                            lock.waitLock(20000);
                                                                                                                                                                                                                                                                                                                                  try {
                                                                                                                                                                                                                                                                                                                                          var st2 = readStore();
                                                                                                                                                                                                                                                                                                                                                  if (!st2.kids) st2.kids = JSON.parse(JSON.stringify(EMPTY_KIDS));
                                                                                                                                                                                                                                                                                                                                                          var k2 = st2.kids;
                                                                                                                                                                                                                                                                                                                                                                  if (b.settings) { k2.kids = b.settings.kids; k2.fixed = b.settings.fixed; k2.rules = b.settings.rules; k2.rewards = b.settings.rewards; k2.levels = b.settings.levels; }
                                                                                                                                                                                                                                                                                                                                                                          var del = st2.deletedIds || [];
                                                                                                                                                                                                                                                                                                                                                                                  (b.log || []).forEach(function (l) {
                                                                                                                                                                                                                                                                                                                                                                                            if (del.indexOf(l.i) >= 0) return;
                                                                                                                                                                                                                                                                                                                                                                                                      for (var q = 0; q < k2.log.length; q++) if (k2.log[q].i === l.i) return;
                                                                                                                                                                                                                                                                                                                                                                                                                l.by = dev.label; // server-side attribution from the paired device
                                                                                                                                                                                                                                                                                                                                                                                                                          k2.log.push(l);
                                                                                                                                                                                                                                                                                                                                                                                                                                  });
                                                                                                                                                                                                                                                                                                                                                                                                                                          (b.weeks || []).forEach(function (w) { k2.weeks = k2.weeks.filter(function (x) { return x.id !== w.id; }); k2.weeks.push(w); });
                                                                                                                                                                                                                                                                                                                                                                                                                                                  (b.del || []).forEach(function (i2) { k2.log = k2.log.filter(function (x) { return x.i !== i2; }); if (del.indexOf(i2) < 0) del.push(i2); });
                                                                                                                                                                                                                                                                                                                                                                                                                                                          st2.deletedIds = del.slice(-1000);
                                                                                                                                                                                                                                                                                                                                                                                                                                                                  st2.serverTs = Date.now();
                                                                                                                                                                                                                                                                                                                                                                                                                                                                          writeStore(st2);
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  return out(stateRes(st2));
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        } finally { lock.releaseLock(); }
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            }
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                return out({ ok: false, error: 'unknown' });
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  } catch (err) {
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      return out({ ok: false, error: 'server' });
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        }
                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        }
