<!DOCTYPE html>  
<html lang="pt-pt">  
<head>  
    <meta charset="UTF-8">  
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">  
    <title>Novo Horizonte - Produção</title>  
    <script src="https://cdn.tailwindcss.com"></script>  
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">  
    <style>  
        @import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700;800;900&display=swap');  
          
        :root {  
            --bg-dark: #0a0e17;  
            --card-bg: #121826;  
            --accent-blue: #3b82f6;  
            --accent-purple: #7c3aed;  
        }  
  
        body {   
            background-color: var(--bg-dark);   
            color: #f1f5f9;   
            font-family: 'Inter', sans-serif;   
            -webkit-tap-highlight-color: transparent;  
        }  
  
        .glass-card {   
            background-color: var(--card-bg);  
            border: 1px solid rgba(255,255,255,0.05);  
        }  
  
        .active-q {  
            background: var(--accent-blue) !important;  
            color: white !important;  
            border-color: var(--accent-blue) !important;  
        }  
  
        .active-zero {  
            background: var(--accent-purple) !important;  
            color: white !important;  
            border-color: var(--accent-purple) !important;  
        }  
  
        .modal-up { animation: modalUp 0.3s ease-out; }  
        @keyframes modalUp { from { transform: translateY(100%); } to { transform: translateY(0); } }  
  
        .custom-scrollbar::-webkit-scrollbar { width: 4px; }  
        .custom-scrollbar::-webkit-scrollbar-thumb { background: #334155; border-radius: 10px; }  
    </style>  
</head>  
<body class="pb-24">  
  
    <!-- Header -->  
    <header class="p-6 pt-10">  
        <div class="max-w-md mx-auto flex items-center justify-between">  
            <div class="flex items-center gap-4">  
                <div class="w-14 h-14 bg-blue-600 rounded-2xl flex items-center justify-center shadow-lg shadow-blue-500/20">  
                    <i class="fas fa-cow text-white text-2xl"></i>  
                </div>  
                <div>  
                    <h1 class="text-xl font-black uppercase italic tracking-tighter leading-none text-white">Novo Horizonte</h1>  
                    <p class="text-[10px] font-bold text-blue-500 uppercase tracking-widest mt-1">Gestão de Produção</p>  
                </div>  
            </div>  
            <div id="badgeCount" class="bg-blue-900/30 text-blue-400 text-[10px] font-black px-4 py-2 rounded-full border border-blue-500/20 uppercase">  
                0 Registos  
            </div>  
        </div>  
    </header>  
  
    <main class="max-w-md mx-auto p-4 space-y-6">  
        <!-- Barra de Pesquisa -->  
        <div class="relative">  
            <i class="fas fa-search absolute left-4 top-1/2 -translate-y-1/2 text-slate-500"></i>  
            <input type="text" id="searchInput" placeholder="Pesquisar Lote ou OP..."   
                class="w-full bg-[#121826] border border-white/5 rounded-2xl py-4 pl-12 pr-4 text-sm font-semibold focus:outline-none focus:border-blue-500/50">  
        </div>  
          
        <!-- Lista de Registos -->  
        <div id="logsContainer" class="space-y-4"></div>  
    </main>  
  
    <!-- Botão Flutuante (Adicionar) -->  
    <button onclick="window.openModal()" class="fixed bottom-8 right-8 w-16 h-16 bg-blue-600 text-white rounded-full shadow-2xl flex items-center justify-center text-2xl active:scale-90 transition-transform z-50">  
        <i class="fas fa-plus"></i>  
    </button>  
  
    <!-- Modal de Registo -->  
    <div id="mainModal" class="hidden fixed inset-0 z-[60] flex items-end justify-center bg-black/80 backdrop-blur-sm">  
        <div class="bg-[#121826] w-full max-w-md rounded-t-[3rem] border-t border-white/10 overflow-hidden modal-up">  
            <div class="bg-blue-600 p-6 flex justify-between items-center text-white">  
                <div>  
                    <p class="text-[10px] font-bold uppercase opacity-80">Produção</p>  
                    <h2 id="modalTitle" class="text-xl font-black uppercase italic">Novo Registo</h2>  
                </div>  
                <button onclick="window.closeModal()" class="w-10 h-10 bg-white/20 rounded-full flex items-center justify-center">  
                    <i class="fas fa-times"></i>  
                </button>  
            </div>  
              
            <form id="entryForm" class="p-6 space-y-6 max-h-[80vh] overflow-y-auto custom-scrollbar pb-10">  
                <div class="space-y-3">  
                    <label class="text-[10px] font-black text-slate-500 uppercase tracking-widest ml-1">Produto</label>  
                    <div class="grid grid-cols-2 gap-3" id="queijoOptions">  
                        <button type="button" data-val="Mussarela Tradicional" class="q-opt p-4 rounded-2xl border border-white/5 bg-white/5 text-[10px] font-bold uppercase text-slate-400">Mussarela Trad.</button>  
                        <button type="button" data-val="Prato Tradicional" class="q-opt p-4 rounded-2xl border border-white/5 bg-white/5 text-[10px] font-bold uppercase text-slate-400">Prato Trad.</button>  
                        <button type="button" data-val="Mussarela Zero" class="q-opt border border-purple-500/30 bg-purple-500/5 p-4 rounded-2xl text-[10px] font-bold uppercase text-purple-400">Mussarela Zero</button>  
                        <button type="button" data-val="Prato Zero" class="q-opt border border-purple-500/30 bg-purple-500/5 p-4 rounded-2xl text-[10px] font-bold uppercase text-purple-400">Prato Zero</button>  
                    </div>  
                </div>  
  
                <div class="grid grid-cols-2 gap-4">  
                    <div class="space-y-2">  
                        <label class="text-[9px] font-bold text-slate-500 uppercase ml-1">Lote</label>  
                        <input id="inLote" type="text" placeholder="TURR" class="w-full bg-white/5 p-4 rounded-2xl font-bold text-white border border-white/5 outline-none">  
                    </div>  
                    <div class="space-y-2">  
                        <label class="text-[9px] font-bold text-slate-500 uppercase ml-1">OP</label>  
                        <input id="inOp" type="text" placeholder="TUT" class="w-full bg-white/5 p-4 rounded-2xl font-bold text-white border border-white/5 outline-none">  
                    </div>  
                </div>  
  
                <div class="grid grid-cols-2 gap-4">  
                    <div class="space-y-2">  
                        <label class="text-[9px] font-bold text-blue-400 uppercase ml-1">Barras</label>  
                        <input id="inBarras" type="number" placeholder="0" class="w-full bg-white/5 p-4 rounded-2xl font-bold text-white border border-white/5 outline-none">  
                    </div>  
                    <div class="space-y-2">  
                        <label class="text-[9px] font-bold text-blue-400 uppercase ml-1">Bruto (Kg)</label>  
                        <input id="inBruto" type="number" step="0.001" placeholder="0,000" class="w-full bg-white/5 p-4 rounded-2xl font-bold text-white border border-white/5 outline-none">  
                    </div>  
                </div>  
  
                <div class="grid grid-cols-2 gap-4">  
                    <div class="space-y-2">  
                        <label class="text-[9px] font-bold text-slate-500 uppercase">Caixas (1.8)</label>  
                        <input id="inCaixas" type="number" placeholder="0" class="w-full bg-white/5 p-4 rounded-2xl font-bold text-white border border-white/5 outline-none">  
                    </div>  
                    <div class="space-y-2">  
                        <label class="text-[9px] font-bold text-slate-500 uppercase">Sobras (0.15)</label>  
                        <input id="inSobras" type="number" placeholder="0" class="w-full bg-white/5 p-4 rounded-2xl font-bold text-white border border-white/5 outline-none">  
                    </div>  
                </div>  
  
                <div class="space-y-2">  
                    <label class="text-[9px] font-bold text-purple-400 uppercase ml-1">Retalho (Kg)</label>  
                    <input id="inRetalho" type="number" step="0.001" placeholder="0,000" class="w-full bg-white/5 p-4 rounded-2xl font-bold text-white border border-white/5 outline-none">  
                </div>  
  
                <div class="space-y-3">  
                    <label class="text-[10px] font-black text-slate-500 uppercase tracking-widest ml-1">Responsável</label>  
                    <div class="grid grid-cols-3 gap-2" id="respOptions">  
                        <button type="button" data-val="Claudio Lucas" class="r-opt py-4 rounded-xl border border-white/5 bg-white/5 text-[9px] font-bold uppercase text-slate-400">Claudio</button>  
                        <button type="button" data-val="Guilherme" class="r-opt py-4 rounded-xl border border-white/5 bg-white/5 text-[9px] font-bold uppercase text-slate-400">Guilherme</button>  
                        <button type="button" data-val="Evenilson" class="r-opt py-4 rounded-xl border border-white/5 bg-white/5 text-[9px] font-bold uppercase text-slate-400">Evenilson</button>  
                    </div>  
                </div>  
  
                <button type="button" onclick="window.saveEntry()" class="w-full bg-blue-600 py-5 rounded-2xl font-black uppercase text-sm shadow-xl shadow-blue-500/20 active:scale-95 transition-all">  
                    Guardar Registo <i class="fas fa-save ml-2"></i>  
                </button>  
            </form>  
        </div>  
    </div>  
  
    <script>  
        // Inicialização de Dados  
        window.appData = JSON.parse(localStorage.getItem('nh_prod_v7') || '[]');  
        window.selectedQ = '';  
        window.selectedR = '';  
        window.editingId = null;  
  
        // Formatação Numérica  
        const fN = (num) => parseFloat(num).toLocaleString('pt-PT', { minimumFractionDigits: 3, maximumFractionDigits: 3 });  
  
        // Controlo do Modal  
        window.openModal = (id = null) => {  
            window.editingId = id;  
            document.getElementById('entryForm').reset();  
            window.selectedQ = ''; window.selectedR = '';  
            document.querySelectorAll('.q-opt, .r-opt').forEach(b => b.classList.remove('active-q', 'active-zero'));  
              
            if(id) {  
                const item = window.appData.find(i => i.id == id);  
                document.getElementById('inLote').value = item.lote;  
                document.getElementById('inOp').value = item.op;  
                document.getElementById('inBarras').value = item.barras;  
                document.getElementById('inBruto').value = item.bruto;  
                document.getElementById('inCaixas').value = item.caixas;  
                document.getElementById('inSobras').value = item.sobras;  
                document.getElementById('inRetalho').value = item.retalho;  
                const qBtn = Array.from(document.querySelectorAll('.q-opt')).find(b => b.dataset.val === item.queijo);  
                if(qBtn) selectQueijo(qBtn);  
                const rBtn = Array.from(document.querySelectorAll('.r-opt')).find(b => b.dataset.val === item.resp);  
                if(rBtn) selectResp(rBtn);  
            }  
            document.getElementById('mainModal').classList.remove('hidden');  
        };  
  
        window.closeModal = () => document.getElementById('mainModal').classList.add('hidden');  
  
        // Seleção de Botões (Produto e Responsável)  
        const selectQueijo = (btn) => {  
            window.selectedQ = btn.dataset.val;  
            document.querySelectorAll('.q-opt').forEach(b => b.classList.remove('active-q', 'active-zero'));  
            btn.classList.add(window.selectedQ.includes('Zero') ? 'active-zero' : 'active-q');  
        };  
  
        const selectResp = (btn) => {  
            window.selectedR = btn.dataset.val;  
            document.querySelectorAll('.r-opt').forEach(b => b.classList.remove('active-q'));  
            btn.classList.add('active-q');  
        };  
  
        document.getElementById('queijoOptions').addEventListener('click', (e) => {  
            const btn = e.target.closest('.q-opt');  
            if(btn) selectQueijo(btn);  
        });  
  
        document.getElementById('respOptions').addEventListener('click', (e) => {  
            const btn = e.target.closest('.r-opt');  
            if(btn) selectResp(btn);  
        });  
  
        // Guardar no LocalStorage  
        window.saveEntry = () => {  
            if(!window.selectedQ || !window.selectedR) return;  
              
            const bruto = parseFloat(document.getElementById('inBruto').value) || 0;  
            const caixas = parseFloat(document.getElementById('inCaixas').value) || 0;  
            const sobras = parseFloat(document.getElementById('inSobras').value) || 0;  
            const fatiado = (caixas * 1.8) + (sobras * 0.15);  
              
            const data = {  
                id: window.editingId || Date.now(),  
                queijo: window.selectedQ,  
                resp: window.selectedR,  
                lote: (document.getElementById('inLote').value || 'S/L').toUpperCase(),  
                op: (document.getElementById('inOp').value || 'S/OP').toUpperCase(),  
                barras: document.getElementById('inBarras').value || 0,  
                bruto: bruto,  
                caixas: caixas,  
                sobras: sobras,  
                retalho: parseFloat(document.getElementById('inRetalho').value) || 0,  
                fatiado: fatiado,  
                rend: bruto > 0 ? ((fatiado / bruto) * 100).toFixed(2) : "0.00",  
                dataStr: new Date().toLocaleDateString('pt-PT')  
            };  
  
            if(window.editingId) window.appData = window.appData.map(i => i.id == window.editingId ? data : i);  
            else window.appData.unshift(data);  
              
            localStorage.setItem('nh_prod_v7', JSON.stringify(window.appData));  
            window.render();  
            window.closeModal();  
        };  
  
        // Método Universal de Cópia  
        window.copyReport = (id) => {  
            const l = window.appData.find(i => i.id == id);  
            if (!l) return;  
  
            const diff = l.bruto - l.fatiado;  
  
            const message = `RELATÓRIO DE PRODUTOS FATIADOS NH 🐮🧀\n\n` +  
                            `Data: ${l.dataStr}\n` +  
                            `OP: ${l.op} | Lote: ${l.lote}\n\n` +  
                            `Produto: ${l.queijo}\n` +  
                            `Responsável: ${l.resp}\n\n` +  
                            `Barras: ${l.barras}\n` +  
                            `Bruto: ${fN(l.bruto)} kg\n` +  
                            `Fatiado: ${fN(l.fatiado)} kg\n` +  
                            `Retalho: ${fN(l.retalho)} kg\n\n` +  
                            `Rendimento: ${l.rend}%\n` +  
                            `Diferença: ${fN(diff)} kg`;  
  
            const textarea = document.createElement("textarea");  
            textarea.value = message;  
            document.body.appendChild(textarea);  
            textarea.select();  
            textarea.setSelectionRange(0, 99999);  
  
            try {  
                document.execCommand("copy");  
                const notice = document.createElement("div");  
                notice.className = "fixed top-10 left-1/2 -translate-x-1/2 z-[200] bg-green-600 text-white px-8 py-4 rounded-2xl font-black shadow-2xl animate-bounce";  
                notice.innerHTML = `<i class="fas fa-check-circle mr-2"></i> COPIADO! Cole no WhatsApp.`;  
                document.body.appendChild(notice);  
                setTimeout(() => notice.remove(), 2500);  
            } catch (err) {  
                console.error("Erro ao copiar", err);  
            }  
            document.body.removeChild(textarea);  
        };  
  
        // Partilha Direta WhatsApp (iOS Fix)  
        window.shareWA = (id) => {  
            const l = window.appData.find(i => i.id == id);  
            if (!l) return;  
            const diff = l.bruto - l.fatiado;  
            const message = `RELATÓRIO NH\nData: ${l.dataStr}\nOP: ${l.op} | Lote: ${l.lote}\n\nProduto: ${l.queijo}\nResp: ${l.resp}\n\nBruto: ${fN(l.bruto)} kg\nFatiado: ${fN(l.fatiado)} kg\nRend: ${l.rend}%\nDif: ${fN(diff)} kg`;  
            const encoded = encodeURIComponent(message);  
            const isIOS = /iPhone|iPad|iPod/i.test(navigator.userAgent);  
            window.location.href = isIOS ? `whatsapp://send?text=${encoded}` : `https://wa.me/?text=${encoded}`;  
        };  
  
        // Eliminar Registo  
        window.deleteEntry = (id) => {  
            if(confirm("Eliminar este registo permanentemente?")) {  
                window.appData = window.appData.filter(i => i.id != id);  
                localStorage.setItem('nh_prod_v7', JSON.stringify(window.appData));  
                window.render();  
            }  
        };  
  
        // Renderização da Interface  
        window.render = () => {  
            const container = document.getElementById('logsContainer');  
            const search = document.getElementById('searchInput').value.toLowerCase();  
            container.innerHTML = '';  
              
            const filtered = window.appData.filter(i =>   
                (i.lote + i.op + i.queijo + i.resp).toLowerCase().includes(search)  
            );  
              
            document.getElementById('badgeCount').innerText = `${filtered.length} Registos`;  
  
            if (filtered.length === 0) {  
                container.innerHTML = `<div class="p-10 text-center text-slate-600 font-bold uppercase text-xs tracking-widest">Nenhum registo encontrado</div>`;  
                return;  
            }  
  
            filtered.forEach(item => {  
                const border = item.queijo.includes('Zero') ? 'border-purple-500/40' : 'border-blue-500/40';  
                const div = document.createElement('div');  
                div.className = `glass-card rounded-[2.5rem] p-5 border-l-4 ${border} transition-all active:scale-[0.98]`;  
                div.innerHTML = `  
                    <div class="flex justify-between items-start mb-4">  
                        <div class="flex-1">  
                            <p class="text-[8px] font-black text-slate-500 uppercase mb-1">Lote ${item.lote} • OP ${item.op}</p>  
                            <h3 class="text-sm font-black text-white uppercase italic leading-tight">${item.queijo}</h3>  
                            <p class="text-[9px] text-blue-400 font-bold uppercase mt-1">${item.resp}</p>  
                        </div>  
                        <div class="flex gap-2 ml-2">  
                            <button onclick="window.copyReport(${item.id})" class="w-10 h-10 rounded-full bg-slate-800 text-yellow-500 flex items-center justify-center shadow-lg active:scale-90 transition-transform">  
                                <i class="fas fa-copy text-[12px]"></i>  
                            </button>  
                            <button onclick="window.shareWA(${item.id})" class="w-10 h-10 rounded-full bg-slate-800 text-green-400 flex items-center justify-center shadow-lg active:scale-90 transition-transform">  
                                <i class="fas fa-share-nodes text-[12px]"></i>  
                            </button>  
                            <button onclick="window.deleteEntry(${item.id})" class="w-10 h-10 rounded-full bg-slate-800 text-red-400 flex items-center justify-center shadow-lg active:scale-90 transition-transform">  
                                <i class="fas fa-trash text-[12px]"></i>  
                            </button>  
                        </div>  
                    </div>  
                    <div class="grid grid-cols-3 gap-2">  
                        <div class="bg-black/20 p-2 rounded-2xl text-center">  
                            <p class="text-[7px] text-slate-500 font-black uppercase">Bruto</p>  
                            <p class="text-[11px] font-black text-white">${fN(item.bruto)}</p>  
                        </div>  
                        <div class="bg-blue-600/5 p-2 rounded-2xl text-center border border-blue-500/10">  
                            <p class="text-[7px] text-blue-500 font-black uppercase">Fatiado</p>  
                            <p class="text-[11px] font-black text-blue-400">${fN(item.fatiado)}</p>  
                        </div>  
                        <div class="bg-orange-500/5 p-2 rounded-2xl text-center">  
                            <p class="text-[7px] text-orange-500 font-black uppercase">Rend.</p>  
                            <p class="text-[11px] font-black text-orange-400">${item.rend}%</p>  
                        </div>  
                    </div>  
                `;  
                container.appendChild(div);  
            });  
        };  
  
        window.onload = () => {  
            document.getElementById('searchInput').addEventListener('input', window.render);  
            window.render();  
        };  
    </script>  
</body>  
</html>  
