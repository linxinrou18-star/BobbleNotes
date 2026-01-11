import React, { useState, useRef, useEffect, useMemo, useCallback } from 'react';
import { Plus, Link as LinkIcon, Trash2, Eye, EyeOff, X, RotateCcw, HelpCircle, BookOpen, Move, ZoomIn, ZoomOut, Maximize, Edit3, Type, Sparkles, Wand2, CircleDot, Palette, MousePointer2, ArrowLeftRight, AlertTriangle, FileX, CornerDownRight, Check, Download, Upload, GitBranch, Save, Copy, FileText, CheckCircle2, Undo2, Redo2 } from 'lucide-react';

// --- Constants ---
const NODE_COLORS = [
  { bg: 'bg-blue-100', border: 'border-blue-300', text: 'text-blue-900', label: '藍' },
  { bg: 'bg-red-100', border: 'border-red-300', text: 'text-red-900', label: '紅' },
  { bg: 'bg-yellow-100', border: 'border-yellow-300', text: 'text-yellow-900', label: '黃' },
  { bg: 'bg-purple-100', border: 'border-purple-300', text: 'text-purple-900', label: '紫' },
  { bg: 'bg-green-100', border: 'border-green-300', text: 'text-green-900', label: '綠' },
  { bg: 'bg-orange-100', border: 'border-orange-300', text: 'text-orange-900', label: '橘' },
  { bg: 'bg-gray-100', border: 'border-gray-300', text: 'text-gray-900', label: '灰' },
];

const LINK_COLORS = [
  { hex: '#94a3b8', label: '預設灰' }, 
  { hex: '#ef4444', label: '衝突紅' }, 
  { hex: '#3b82f6', label: '同盟藍' }, 
  { hex: '#22c55e', label: '和平綠' }, 
  { hex: '#a855f7', label: '關聯紫' }, 
];

const SIZES = {
  sm: { w: 100, h: 50, text: 'text-xs' },
  md: { w: 144, h: 72, text: 'text-sm' }, 
  lg: { w: 180, h: 90, text: 'text-lg font-bold' },
  xl: { w: 220, h: 110, text: 'text-xl font-bold' },
};

// Removed history specific suggestions, kept generic structure
const SUGGESTION_DB = {
  '預設': ['原因', '影響', '起因', '結果', '包含', '導致', '特徵', '時間', '地點', '關鍵人物'] 
};

export default function HistoryBubbleMap() {
  const [nodes, setNodes] = useState([]);
  const [edges, setEdges] = useState([]);
  const [view, setView] = useState({ x: 0, y: 0, zoom: 0.9 }); 
  
  // History State
  const [history, setHistory] = useState([]);
  const [future, setFuture] = useState([]); // New: For Redo
  
  const [selectedNodeId, setSelectedNodeId] = useState(null);
  const [selectedEdgeId, setSelectedEdgeId] = useState(null); 
  const [isEditing, setIsEditing] = useState(false);
  const [mode, setMode] = useState('move'); 
  const [isStudyMode, setIsStudyMode] = useState(false);
  const [showHelp, setShowHelp] = useState(true);
  
  // Modals
  const [showResetConfirm, setShowResetConfirm] = useState(false);
  const [showSaveModal, setShowSaveModal] = useState(false); 
  const [saveCode, setSaveCode] = useState(''); 
  const [loadCode, setLoadCode] = useState(''); 
  const [lastSavedTime, setLastSavedTime] = useState(null);
  
  const [isPanning, setIsPanning] = useState(false);
  const [draggingId, setDraggingId] = useState(null);
  const [tempLink, setTempLink] = useState(null); 
  const dragOffset = useRef({ x: 0, y: 0 });
  const lastMousePos = useRef({ x: 0, y: 0 }); 
  const touchStartDist = useRef(null);
  const startZoom = useRef(1);
  const containerRef = useRef(null);
  const fileInputRef = useRef(null);
  
  // Refs for Drag History
  const dragStartSnapshot = useRef(null);

  // --- History Management ---
  const addToHistory = () => {
    const currentState = { nodes: JSON.parse(JSON.stringify(nodes)), edges: JSON.parse(JSON.stringify(edges)) };
    setHistory(prev => {
        // Limit history to 50 steps
        const newHistory = [...prev, currentState];
        if (newHistory.length > 50) return newHistory.slice(newHistory.length - 50);
        return newHistory;
    });
    setFuture([]); // Clear future stack when a new action is performed
  };

  const handleUndo = () => {
    if (history.length === 0) return;
    
    const previousState = history[history.length - 1];
    const currentState = { nodes: JSON.parse(JSON.stringify(nodes)), edges: JSON.parse(JSON.stringify(edges)) };
    
    // Save current state to future before undoing
    setFuture(prev => [...prev, currentState]);
    
    setNodes(previousState.nodes);
    setEdges(previousState.edges);
    setHistory(prev => prev.slice(0, prev.length - 1));
    
    // Reset selection to avoid editing errors
    setSelectedNodeId(null);
    setSelectedEdgeId(null);
    setIsEditing(false);
  };

  const handleRedo = () => {
    if (future.length === 0) return;

    const nextState = future[future.length - 1];
    const currentState = { nodes: JSON.parse(JSON.stringify(nodes)), edges: JSON.parse(JSON.stringify(edges)) };

    // Save current state to history before redoing
    setHistory(prev => [...prev, currentState]);

    setNodes(nextState.nodes);
    setEdges(nextState.edges);
    setFuture(prev => prev.slice(0, prev.length - 1));

    // Reset selection
    setSelectedNodeId(null);
    setSelectedEdgeId(null);
    setIsEditing(false);
  };

  // --- Reset Helper ---
  const resetInteractionState = () => {
    setSelectedNodeId(null);
    setSelectedEdgeId(null);
    setIsEditing(false);
    setMode('move');
    setIsStudyMode(false);
  };

  const clearBoard = () => {
    addToHistory(); // Save before clearing
    setNodes([]);
    setEdges([]);
    resetInteractionState();
    setShowResetConfirm(false);
  };

  // --- Local Storage Management ---
  const saveToLocalStorage = () => {
    try {
        const data = { nodes, edges, view, timestamp: new Date().toISOString() };
        localStorage.setItem('memoryBubbleData_HistoryTextbook_V22', JSON.stringify(data));
        setLastSavedTime(new Date());
    } catch (e) {
        console.error("Local storage save failed", e);
    }
  };

  useEffect(() => {
    const savedData = localStorage.getItem('memoryBubbleData_HistoryTextbook_V22');
    if (savedData) {
      try {
        const parsed = JSON.parse(savedData);
        setNodes(parsed.nodes || []);
        setEdges(parsed.edges || []);
        setView(parsed.view || { x: window.innerWidth / 2, y: window.innerHeight / 2, zoom: 0.8 });
        setShowHelp(false);
        setLastSavedTime(parsed.timestamp ? new Date(parsed.timestamp) : new Date());
      } catch (e) {
        console.error("Load failed", e);
      }
    } else {
       const w = containerRef.current ? containerRef.current.clientWidth : window.innerWidth;
       const h = containerRef.current ? containerRef.current.clientHeight : window.innerHeight;
       setView({ x: w / 2, y: h / 2, zoom: 1 });
    }
  }, []);

  // Auto-save debounced
  useEffect(() => {
    if (nodes.length > 0 || !showHelp) {
      const timer = setTimeout(saveToLocalStorage, 2000);
      return () => clearTimeout(timer);
    }
  }, [nodes, edges, view, showHelp]);

  // --- File Export / Import ---
  const handleExport = () => {
    const dataStr = JSON.stringify({ nodes, edges, view });
    const dataUri = 'data:application/json;charset=utf-8,'+ encodeURIComponent(dataStr);
    const exportFileDefaultName = `history-map-${new Date().toISOString().slice(0,10)}.json`;

    const linkElement = document.createElement('a');
    linkElement.setAttribute('href', dataUri);
    linkElement.setAttribute('download', exportFileDefaultName);
    linkElement.click();
  };

  const handleImport = (event) => {
    const file = event.target.files[0];
    if (!file) return;

    const reader = new FileReader();
    reader.onload = (e) => {
      try {
        const content = JSON.parse(e.target.result);
        if (content.nodes && content.edges) {
          addToHistory(); // Save current before import
          setNodes(content.nodes);
          setEdges(content.edges);
          if (content.view) setView(content.view);
          
          resetInteractionState(); 
          
          alert('讀取成功！');
          setShowSaveModal(false);
        } else {
          alert('檔案格式錯誤，請確認檔案是否正確。');
        }
      } catch (err) {
        alert('讀取失敗，檔案可能已損毀。');
      }
    };
    reader.readAsText(file);
    event.target.value = '';
  };

  // --- Code Export / Import ---
  const generateSaveCode = () => {
      const dataStr = JSON.stringify({ nodes, edges, view });
      setSaveCode(btoa(unescape(encodeURIComponent(dataStr))));
  };

  const loadFromCode = () => {
      try {
          const jsonStr = decodeURIComponent(escape(atob(loadCode)));
          const content = JSON.parse(jsonStr);
          if (content.nodes && content.edges) {
            addToHistory(); // Save current before import
            setNodes(content.nodes);
            setEdges(content.edges);
            if (content.view) setView(content.view);
            
            resetInteractionState();

            alert('代碼讀取成功！');
            setShowSaveModal(false);
            setLoadCode('');
          }
      } catch (e) {
          alert('無效的存檔代碼，請檢查是否複製完整。');
      }
  };

  const copyToClipboard = () => {
      navigator.clipboard.writeText(saveCode);
      alert("已複製到剪貼簿！");
  };

  // --- Force Directed Layout ---
  const organizeNodes = useCallback(() => {
    addToHistory(); // Save before organizing
    let currentNodes = JSON.parse(JSON.stringify(nodes));
    const center = { x: 0, y: 0 };
    
    for (let i = 0; i < 250; i++) { 
      for (let j = 0; j < currentNodes.length; j++) {
        for (let k = j + 1; k < currentNodes.length; k++) {
          const dx = currentNodes[j].x - currentNodes[k].x;
          const dy = currentNodes[j].y - currentNodes[k].y;
          const dist = Math.sqrt(dx * dx + dy * dy) || 1;
          
          const sizeA = SIZES[currentNodes[j].size || 'md'].w;
          const sizeB = SIZES[currentNodes[k].size || 'md'].w;
          const minDist = (sizeA + sizeB) / 1.5 + 50; 

          if (dist < 800) { 
            let force = 60000 / (dist * dist);
            if (dist < minDist) force *= 5; 

            const fx = (dx / dist) * force;
            const fy = (dy / dist) * force;
            currentNodes[j].x += fx;
            currentNodes[j].y += fy;
            currentNodes[k].x -= fx;
            currentNodes[k].y -= fy;
          }
        }
      }

      edges.forEach(edge => {
        const source = currentNodes.find(n => n.id === edge.source);
        const target = currentNodes.find(n => n.id === edge.target);
        if (source && target) {
          const dx = target.x - source.x;
          const dy = target.y - source.y;
          const dist = Math.sqrt(dx * dx + dy * dy) || 1;
          
          const restingLength = 350; 
          const force = (dist - restingLength) * 0.02; 
          
          const fx = (dx / dist) * force;
          const fy = (dy / dist) * force;
          source.x += fx;
          source.y += fy;
          target.x -= fx;
          target.y -= fy;
        }
      });

      currentNodes.forEach(node => {
        const dx = center.x - node.x;
        const dy = center.y - node.y;
        node.x += dx * 0.003; 
        node.y += dy * 0.003;
      });
    }

    setNodes(currentNodes);
    const w = containerRef.current ? containerRef.current.clientWidth : window.innerWidth;
    const h = containerRef.current ? containerRef.current.clientHeight : window.innerHeight;
    setView({ x: w / 2, y: h / 2, zoom: 0.65 });
  }, [nodes, edges]);

  // --- Interactions ---
  const handleWheel = (e) => {
    if (e.ctrlKey) e.preventDefault();
    const scaleAmount = -e.deltaY * 0.001;
    const newZoom = Math.min(Math.max(view.zoom + scaleAmount, 0.1), 3);
    setView(prev => ({ ...prev, zoom: newZoom }));
  };

  const handleZoom = (delta) => {
    setView(prev => ({ ...prev, zoom: Math.min(Math.max(prev.zoom + delta, 0.1), 3) }));
  };

  const resetView = () => {
    if (containerRef.current) {
        setView({ x: containerRef.current.clientWidth / 2, y: containerRef.current.clientHeight / 2, zoom: 0.65 });
    }
  };

  const getDistance = (touches) => {
    const dx = touches[0].clientX - touches[1].clientX;
    const dy = touches[0].clientY - touches[1].clientY;
    return Math.sqrt(dx * dx + dy * dy);
  };

  const handleTouchStart = (e) => {
    if (e.touches.length === 2) {
      e.preventDefault(); 
      touchStartDist.current = getDistance(e.touches);
      startZoom.current = view.zoom;
    }
  };

  const handleTouchMove = (e) => {
    if (e.touches.length === 2 && touchStartDist.current) {
      e.preventDefault();
      const currentDist = getDistance(e.touches);
      const ratio = currentDist / touchStartDist.current;
      const newZoom = Math.min(Math.max(startZoom.current * ratio, 0.1), 3);
      // Throttle zoom updates too if needed, but usually zoom is less frequent
      setView(prev => ({ ...prev, zoom: newZoom }));
    }
  };

  const handleTouchEnd = () => {
    touchStartDist.current = null;
  };

  const handleCanvasPointerDown = (e) => {
    if (e.target === e.currentTarget) {
      setSelectedNodeId(null);
      setSelectedEdgeId(null);
      setIsEditing(false); 
    }

    if (!draggingId && !tempLink) {
      setIsPanning(true);
      lastMousePos.current = { x: e.clientX, y: e.clientY };
      e.target.setPointerCapture(e.pointerId);
    }
  };

  const handlePointerMove = (e) => {
    e.preventDefault(); // Important: Prevent default browser handling (scrolling)
    
    // Removed requestAnimationFrame throttling for instant feedback
    const containerRect = containerRef.current.getBoundingClientRect();
    const mouseX = (e.clientX - containerRect.left - view.x) / view.zoom;
    const mouseY = (e.clientY - containerRect.top - view.y) / view.zoom;
    const clientX = e.clientX;
    const clientY = e.clientY;

    if (tempLink) {
        setTempLink(prev => ({ ...prev, endX: mouseX, endY: mouseY }));
    } else if (isPanning) {
        const dx = clientX - lastMousePos.current.x;
        const dy = clientY - lastMousePos.current.y;
        setView(prev => ({ ...prev, x: prev.x + dx, y: prev.y + dy }));
        lastMousePos.current = { x: clientX, y: clientY };
    } else if (draggingId) {
        const newX = mouseX + dragOffset.current.x;
        const newY = mouseY + dragOffset.current.y;
        setNodes(prevNodes => prevNodes.map(n => n.id === draggingId ? { ...n, x: newX, y: newY } : n));
    }
  };

  const handlePointerUp = (e) => {
    // End dragging logic - Commit history if moved significantly
    if (draggingId && dragStartSnapshot.current) {
        // Compare with start state
        const originalNode = dragStartSnapshot.current.nodes.find(n => n.id === draggingId);
        const currentNode = nodes.find(n => n.id === draggingId);
        if (originalNode && currentNode && (originalNode.x !== currentNode.x || originalNode.y !== currentNode.y)) {
            // Something changed, but we need to push the *previous* state to history
            setHistory(prev => {
                const newHistory = [...prev, dragStartSnapshot.current];
                if (newHistory.length > 50) return newHistory.slice(newHistory.length - 50);
                return newHistory;
            });
            setFuture([]); // Clear future
        }
        dragStartSnapshot.current = null;
    }

    setTempLink(null);
    setIsPanning(false);
    setDraggingId(null);
    
    // Check if element is still valid before releasing capture
    if(e.target && e.target.releasePointerCapture) {
        try {
            e.target.releasePointerCapture(e.pointerId);
        } catch(err) {
            // Ignore error if pointer not captured
        }
    }
  };

  const addNode = () => {
    addToHistory();
    const w = containerRef.current ? containerRef.current.clientWidth : window.innerWidth;
    const h = containerRef.current ? containerRef.current.clientHeight : window.innerHeight;
    
    const newNode = {
      id: crypto.randomUUID(),
      x: (Math.random() * 40 - 20),
      y: (Math.random() * 40 - 20),
      text: '新名詞',
      description: '',
      colorIndex: 0, 
      size: 'md'     
    };
    
    if (nodes.length === 0) {
        setView({ x: w / 2, y: h / 2, zoom: 0.8 });
    }

    setNodes([...nodes, newNode]);
    setSelectedNodeId(newNode.id);
    setSelectedEdgeId(null); 
    setIsEditing(true); 
    setMode('move'); 
  };

  const branchFromSelected = () => {
    if (!selectedNodeId) return;
    addToHistory();
    const parent = nodes.find(n => n.id === selectedNodeId);
    if (!parent) return;

    const angle = Math.random() * Math.PI * 2;
    const offset = 350;
    const newNode = {
      id: crypto.randomUUID(),
      x: parent.x + Math.cos(angle) * offset,
      y: parent.y + Math.sin(angle) * offset,
      text: '分支名詞',
      description: '',
      colorIndex: 0,
      size: 'md'
    };
    
    setNodes([...nodes, newNode]);
    setEdges([...edges, { 
      id: crypto.randomUUID(), 
      source: parent.id, 
      target: newNode.id, 
      label: '', 
      color: '#ef4444'
    }]);
    
    setSelectedNodeId(newNode.id);
    setIsEditing(true);
  };

  const handleNodePointerDown = (e, id) => {
    e.stopPropagation(); 
    // Important for touch: prevents scrolling while interacting with nodes
    e.preventDefault(); 
    
    if (isStudyMode) return;

    if (mode === 'link') {
        if (selectedNodeId === null) {
            setSelectedNodeId(id); 
        } else if (selectedNodeId === id) {
            setSelectedNodeId(null); 
        } else {
            // Create link
            const exists = edges.find(
                edge => (edge.source === selectedNodeId && edge.target === id) || 
                        (edge.source === id && edge.target === selectedNodeId)
            );
            if (!exists) {
                addToHistory(); // Save before linking
                setEdges([...edges, { id: crypto.randomUUID(), source: selectedNodeId, target: id, label: '', color: '#ef4444' }]);
            }
            setSelectedNodeId(null); 
        }
        return;
    }

    const containerRect = containerRef.current.getBoundingClientRect();
    const mouseX = (e.clientX - containerRect.left - view.x) / view.zoom;
    const mouseY = (e.clientY - containerRect.top - view.y) / view.zoom;
    
    const node = nodes.find(n => n.id === id);
    if (node) {
      dragOffset.current = {
        x: node.x - mouseX,
        y: node.y - mouseY
      };
      // Save snapshot for history (used in handlePointerUp)
      dragStartSnapshot.current = { nodes: JSON.parse(JSON.stringify(nodes)), edges: JSON.parse(JSON.stringify(edges)) };
    }

    setDraggingId(id);
    setSelectedNodeId(id); 
    setIsEditing(false); 
    setSelectedEdgeId(null);
    
    e.target.setPointerCapture(e.pointerId);
  };

  const handleNodeDoubleClick = (e, id) => {
    e.stopPropagation();
    if (isStudyMode) return;
    setSelectedNodeId(id);
    setSelectedEdgeId(null); 
    setIsEditing(true); 
  };

  const handleLinkStart = (e, sourceId) => {
    e.stopPropagation();
    e.preventDefault(); 
    if (isStudyMode) return;
    
    setSelectedEdgeId(null);
    setIsEditing(false);

    const sourceNode = nodes.find(n => n.id === sourceId);
    setTempLink({ 
      sourceId, 
      startX: sourceNode.x, 
      startY: sourceNode.y,
      endX: sourceNode.x, 
      endY: sourceNode.y 
    });
  };

  const handleNodePointerUp = (e, targetId) => {
    if (tempLink && tempLink.sourceId !== targetId) {
       const exists = edges.find(
          edge => (edge.source === tempLink.sourceId && edge.target === targetId) || 
                  (edge.source === targetId && edge.target === tempLink.sourceId)
        );
        if (!exists) {
          addToHistory(); // Save before linking via drag
          setEdges([...edges, { id: crypto.randomUUID(), source: tempLink.sourceId, target: targetId, label: '', color: '#ef4444' }]);
        }
        setTempLink(null);
        setSelectedNodeId(targetId);
        setSelectedEdgeId(null);
        setIsEditing(true);
    }
  };

  const updateNodeData = (id, field, value) => {
    setNodes(nodes.map(n => n.id === id ? { ...n, [field]: value } : n));
  };
  
  const updateEdgeData = (id, field, value) => {
    setEdges(edges.map(e => e.id === id ? { ...e, [field]: value } : e));
  };

  const reverseEdge = (edgeId) => {
    addToHistory();
    setEdges(edges.map(e => {
      if (e.id === edgeId) {
        return { ...e, source: e.target, target: e.source };
      }
      return e;
    }));
  };

  const selectedNode = nodes.find(n => n.id === selectedNodeId);
  const selectedEdge = edges.find(e => e.id === selectedEdgeId);

  // Helper boolean to control panel visibility cleanly
  const showEditPanel = (selectedNode && isEditing) || (selectedEdge && isEditing);

  const suggestions = useMemo(() => {
    if (!selectedNode) return [];
    let results = [];
    let mode = 'create'; 
    let searchTexts = [];

    const isPlaceholder = selectedNode.text === '新名詞' || selectedNode.text === '分支名詞' || selectedNode.text.trim() === '';
    
    if (isPlaceholder) {
      const parentEdges = edges.filter(e => e.target === selectedNode.id);
      if (parentEdges.length > 0) {
        mode = 'update'; 
        parentEdges.forEach(edge => {
          const parent = nodes.find(n => n.id === edge.source);
          if (parent) searchTexts.push(parent.text);
        });
      } else {
        mode = 'update';
        searchTexts.push('預設'); 
      }
    } else {
      mode = 'create';
      searchTexts.push(selectedNode.text);
    }

    searchTexts.forEach(text => {
       const lowerText = text.toLowerCase();
       Object.keys(SUGGESTION_DB).forEach(key => {
        if (lowerText.includes(key.toLowerCase()) || key.toLowerCase().includes(lowerText)) {
          const potential = SUGGESTION_DB[key];
          potential.forEach(term => {
            const alreadyExists = results.some(r => r.term === term);
            const isSelf = term === text;
            if (!isSelf && !alreadyExists) {
               results.push({ term, mode, source: text });
            }
          });
        }
      });
    });

    if (results.length === 0) {
      const fallback = SUGGESTION_DB['預設'];
      const randoms = fallback.sort(() => 0.5 - Math.random()).slice(0, 4);
      results = randoms.map(term => ({ term, mode, source: '系統' }));
    }

    return results.slice(0, 6);
  }, [selectedNode, nodes, edges]); 

  const applySuggestion = (suggestion) => {
     addToHistory();
     if (suggestion.mode === 'update') {
        updateNodeData(selectedNode.id, 'text', suggestion.term);
     } else {
        const offset = 350; 
        const angle = Math.random() * Math.PI * 2;
        const newNode = {
          id: crypto.randomUUID(),
          x: selectedNode.x + Math.cos(angle) * offset,
          y: selectedNode.y + Math.sin(angle) * offset,
          text: suggestion.term,
          description: '自動生成的關聯名詞',
          colorIndex: 0, 
          size: 'md'
        };
        setNodes([...nodes, newNode]);
        setEdges([...edges, { id: crypto.randomUUID(), source: selectedNode.id, target: newNode.id, label: '相關', color: '#ef4444' }]);
        setSelectedNodeId(newNode.id);
        setSelectedEdgeId(null);
        setIsEditing(true);
     }
  };

  const renderEdges = () => {
    return edges.map(edge => {
      const source = nodes.find(n => n.id === edge.source);
      const target = nodes.find(n => n.id === edge.target);
      if (!source || !target) return null;

      const tW = SIZES[target.size || 'md'].w / 2 + 5;
      const tH = SIZES[target.size || 'md'].h / 2 + 5;
      
      const dx = target.x - source.x;
      const dy = target.y - source.y;
      const angle = Math.atan2(dy, dx);
      const radiusAtAngle = (tW * tH) / Math.sqrt(Math.pow(tH * Math.cos(angle), 2) + Math.pow(tW * Math.sin(angle), 2));
      
      const endX = target.x - Math.cos(angle) * radiusAtAngle;
      const endY = target.y - Math.sin(angle) * radiusAtAngle;

      const sW = SIZES[source.size || 'md'].w / 2 + 5;
      const sH = SIZES[source.size || 'md'].h / 2 + 5;
      const radiusAtAngleSource = (sW * sH) / Math.sqrt(Math.pow(sH * Math.cos(angle), 2) + Math.pow(sW * Math.sin(angle), 2));
      
      const startX = source.x + Math.cos(angle) * radiusAtAngleSource;
      const startY = source.y + Math.sin(angle) * radiusAtAngleSource;

      const midX = (startX + endX) / 2;
      const midY = (startY + endY) / 2;
      const isSelected = selectedEdgeId === edge.id;
      const lineColor = edge.color || '#94a3b8';

      return (
        <g key={edge.id} onClick={(e) => { e.stopPropagation(); if(!isStudyMode) { setSelectedEdgeId(edge.id); setSelectedNodeId(null); setIsEditing(true); } }} className="cursor-pointer group pointer-events-auto">
          <defs>
            <marker id={`arrow-${edge.id}`} markerWidth="12" markerHeight="12" refX="10" refY="6" orient="auto" markerUnits="userSpaceOnUse">
              <path d="M0,0 L0,12 L12,6 z" fill={lineColor} />
            </marker>
          </defs>
          <line x1={startX} y1={startY} x2={endX} y2={endY} stroke="transparent" strokeWidth="25" />
          {isSelected && (
             <line x1={startX} y1={startY} x2={endX} y2={endY} stroke="#d8b4fe" strokeWidth="10" strokeLinecap="round" className="opacity-60"/>
          )}
          <line x1={startX} y1={startY} x2={endX} y2={endY} stroke={lineColor} strokeWidth="3" strokeLinecap="round" markerEnd={`url(#arrow-${edge.id})`} className="transition-colors duration-200"/>
          {edge.label && (
             <rect x={midX - (edge.label.length * 6) - 6} y={midY - 12} width={(edge.label.length * 12) + 12} height="24" rx="6" fill="white" className="opacity-90 shadow-sm"/>
          )}
          <text x={midX} y={midY} dy="5" textAnchor="middle" fill={isSelected ? "#7e22ce" : "#64748b"} fontSize="12" fontWeight="bold" className="pointer-events-none select-none">
            {edge.label}
          </text>
        </g>
      );
    });
  };

  return (
    <div className="flex flex-col h-screen bg-slate-50 overflow-hidden font-sans select-none">
      <div className="bg-white shadow-sm p-3 z-30 flex flex-wrap items-center justify-between gap-2 border-b border-slate-200">
        <div className="flex items-center gap-2">
          <div className="w-8 h-8 bg-amber-500 rounded-lg flex items-center justify-center text-white font-bold text-lg">史</div>
          
          <button 
            onClick={() => { setShowSaveModal(true); generateSaveCode(); }}
            className="flex items-center gap-1.5 px-3 py-1.5 bg-blue-50 text-blue-600 rounded-lg text-sm font-bold hover:bg-blue-100 transition-colors ml-1"
          >
            <Save size={16} /> <span className="hidden sm:inline">存檔</span>
          </button>

          {/* Undo / Redo Buttons */}
          <div className="flex bg-slate-100 rounded-lg p-0.5 ml-1">
            <button 
                onClick={handleUndo}
                disabled={history.length === 0}
                className={`p-1.5 rounded-md transition-all ${history.length > 0 ? 'text-slate-600 hover:bg-white hover:shadow-sm' : 'text-slate-300'}`}
                title="復原 (Undo)"
            >
                <Undo2 size={18} /> 
            </button>
            <div className="w-px bg-slate-300 my-1 mx-0.5"></div>
            <button 
                onClick={handleRedo}
                disabled={future.length === 0}
                className={`p-1.5 rounded-md transition-all ${future.length > 0 ? 'text-slate-600 hover:bg-white hover:shadow-sm' : 'text-slate-300'}`}
                title="重做 (Redo)"
            >
                <Redo2 size={18} /> 
            </button>
          </div>
        </div>

        <div className="flex items-center gap-2">
           <button
            onClick={() => { setMode(mode === 'link' ? 'move' : 'link'); setSelectedNodeId(null); }}
            className={`px-3 py-1.5 rounded-lg text-sm font-medium transition-colors flex items-center gap-1 ${
              mode === 'link' ? 'bg-purple-100 text-purple-700 ring-2 ring-purple-300' : 'bg-slate-100 text-slate-600 hover:bg-slate-200'
            }`}
          >
            <LinkIcon size={16} />
            <span className="hidden sm:inline">連結模式</span>
          </button>

          <button onClick={organizeNodes} className="px-3 py-1.5 bg-slate-100 hover:bg-purple-100 hover:text-purple-600 text-slate-600 rounded-lg text-sm font-medium transition-colors flex items-center gap-1">
            <Wand2 size={16} /> <span className="hidden sm:inline">整理</span>
          </button>
          
          <button
            onClick={() => {
              addToHistory();
              if(selectedNodeId) {
                  setNodes(nodes.filter(n => n.id !== selectedNodeId));
                  setEdges(edges.filter(edge => edge.source !== selectedNodeId && edge.target !== selectedNodeId));
                  setSelectedNodeId(null);
                  setIsEditing(false);
              } else if(selectedEdgeId) {
                  setEdges(edges.filter(e => e.id !== selectedEdgeId));
                  setSelectedEdgeId(null);
                  setIsEditing(false);
              }
            }}
            disabled={!selectedNodeId && !selectedEdgeId}
            className={`px-3 py-1.5 rounded-lg text-sm font-medium transition-colors flex items-center gap-1 ${
               (selectedNodeId || selectedEdgeId) ? 'bg-red-50 text-red-600 hover:bg-red-100' : 'bg-slate-50 text-slate-300'
            }`}
          >
            <Trash2 size={16} />
          </button>
        </div>

        <button
          onClick={() => {
            setIsStudyMode(!isStudyMode);
            setSelectedNodeId(null);
            setSelectedEdgeId(null);
            setIsEditing(false);
            setMode('move');
          }}
          className={`px-3 py-2 rounded-full font-bold text-sm shadow-sm transition-all flex items-center gap-2 border whitespace-nowrap ${
            isStudyMode 
              ? 'bg-amber-100 border-amber-300 text-amber-800 ring-2 ring-amber-200' 
              : 'bg-white border-slate-300 text-slate-700 hover:bg-slate-50'
          }`}
        >
          {isStudyMode ? <EyeOff size={18} /> : <Eye size={18} />}
          {isStudyMode ? '背誦' : '背誦'}
        </button>
      </div>

      <div 
        ref={containerRef}
        className={`relative flex-1 bg-slate-50 overflow-hidden touch-none ${mode === 'link' ? 'cursor-crosshair' : 'cursor-move'}`}
        style={{ touchAction: 'none' }} // --- CRITICAL FIX FOR TOUCH LAG ---
        onWheel={handleWheel}
        onTouchStart={handleTouchStart}
        onTouchMove={handleTouchMove}
        onTouchEnd={handleTouchEnd}
        onPointerDown={handleCanvasPointerDown}
        onPointerMove={handlePointerMove}
        onPointerUp={handlePointerUp}
        onPointerLeave={handlePointerUp}
      >
         <div className="absolute top-2 right-2 text-xs text-slate-400 pointer-events-none z-10 hidden sm:block">
          {mode === 'link' ? '🔗 連結模式：請依序點擊兩個泡泡' : '點擊選取 • 點兩下編輯'}
        </div>

        {/* --- Empty State Rescue UI --- */}
        {nodes.length === 0 && (
          <div className="absolute inset-0 flex items-center justify-center pointer-events-none z-20">
             <div className="bg-white/90 p-6 rounded-2xl shadow-xl border-2 border-dashed border-slate-300 text-center pointer-events-auto max-w-sm mx-4 backdrop-blur-sm animate-in zoom-in-95 duration-300">
                <div className="w-16 h-16 bg-blue-100 text-blue-600 rounded-full flex items-center justify-center mx-auto mb-4">
                   <Sparkles size={32} />
                </div>
                <h3 className="text-xl font-bold text-slate-800 mb-2">這裡空空如也？</h3>
                <p className="text-slate-500 mb-6 text-sm leading-relaxed">您的畫布目前沒有任何泡泡。您可以新增一個空白泡泡開始您的創作。</p>
                <div className="flex flex-col gap-3 justify-center">
                   <button onClick={addNode} className="w-full px-4 py-2.5 bg-white border border-slate-300 rounded-xl font-bold text-slate-600 hover:bg-slate-50 transition-all flex items-center justify-center gap-2">
                      <Plus size={18} /> 新增空白泡泡
                   </button>
                </div>
             </div>
          </div>
        )}

        <div 
          style={{
            transform: `translate(${view.x}px, ${view.y}px) scale(${view.zoom})`,
            transformOrigin: '0 0',
            width: '100%',
            height: '100%',
            position: 'absolute',
            top: 0, left: 0,
            willChange: 'transform',
            pointerEvents: 'none' // Pass pointer events through this wrapper
          }}
        >
          <div className="absolute inset-[-4000px] opacity-10 pointer-events-none" 
               style={{ 
                 backgroundImage: 'radial-gradient(#64748b 1px, transparent 1px)', 
                 backgroundSize: '40px 40px' 
               }} 
          />

          {/* 渲染順序交換：現在先渲染泡泡，再渲染 SVG，讓箭頭顯示在泡泡上方 */}

          {nodes.map((node) => {
            const sizeStyle = SIZES[node.size || 'md'];
            const colorStyle = NODE_COLORS[node.colorIndex || 0];
            const isTarget = mode === 'link' && selectedNodeId && selectedNodeId !== node.id;
            const isEditingNode = selectedNodeId === node.id && isEditing;
            
            return (
              <div
                key={node.id}
                onPointerDown={(e) => handleNodePointerDown(e, node.id)}
                onDoubleClick={(e) => handleNodeDoubleClick(e, node.id)}
                onPointerUp={(e) => handleNodePointerUp(e, node.id)}
                style={{
                  transform: `translate(${node.x - sizeStyle.w / 2}px, ${node.y - sizeStyle.h / 2}px)`,
                  width: sizeStyle.w,
                  height: sizeStyle.h,
                  position: 'absolute', top: 0, left: 0,
                }}
                // Added pointer-events-auto to ensure nodes catch clicks
                className={`
                  flex items-center justify-center p-2 text-center group
                  rounded-2xl shadow-md border-2 transition-all duration-200 pointer-events-auto
                  ${colorStyle.bg} ${colorStyle.border} ${colorStyle.text}
                  ${selectedNodeId === node.id ? 'ring-4 ring-offset-2 ring-blue-300 z-20 shadow-xl' : ''}
                  ${isTarget ? 'hover:ring-4 hover:ring-purple-300 cursor-pointer' : ''}
                  ${mode === 'move' ? 'cursor-grab active:cursor-grabbing hover:scale-105' : ''}
                `}
              >
                {!isStudyMode && mode === 'move' && !isEditingNode && (
                  <div 
                    onPointerDown={(e) => handleLinkStart(e, node.id)}
                    className="absolute -top-3 left-1/2 -translate-x-1/2 w-6 h-6 bg-white border-2 border-purple-500 rounded-full flex items-center justify-center opacity-0 group-hover:opacity-100 transition-opacity cursor-crosshair z-30 shadow-sm hover:scale-110 active:scale-95"
                    title="拖曳此處建立連結"
                  >
                    <div className="w-2 h-2 bg-purple-500 rounded-full" />
                  </div>
                )}

                {isStudyMode ? (
                  <div className="relative w-full h-full flex items-center justify-center">
                     <div className={`blur-md select-none opacity-20 transition-all duration-200 ${sizeStyle.text}`}>
                       {node.text}
                     </div>
                     <span className="absolute inset-0 flex items-center justify-center text-slate-400 font-bold opacity-50">?</span>
                  </div>
                ) : isEditingNode ? (
                  <textarea
                    autoFocus
                    onFocus={() => addToHistory()}
                    value={node.text}
                    onChange={(e) => updateNodeData(node.id, 'text', e.target.value)}
                    onPointerDown={(e) => e.stopPropagation()} 
                    className={`w-full h-full bg-transparent text-center outline-none resize-none pt-1 text-base`} 
                    placeholder="輸入..."
                  />
                ) : (
                  <span className={`leading-tight pointer-events-none px-1 select-none line-clamp-3 ${sizeStyle.text}`}>
                    {node.text}
                  </span>
                )}
              </div>
            );
          })}

          {/* SVG 移到這裡，確保顯示在泡泡上方 */}
          <svg className="absolute inset-[-4000px] w-[10000px] h-[10000px] overflow-visible pointer-events-none">
             <g transform="translate(4000, 4000)"> 
               {nodes.length > 0 && renderEdges()}
               {tempLink && (
                 <line x1={tempLink.startX} y1={tempLink.startY} x2={tempLink.endX} y2={tempLink.endY} stroke="#a855f7" strokeWidth="3" strokeDasharray="6,4" className="animate-pulse"/>
               )}
             </g>
          </svg>
        </div>

        <div className="fixed bottom-60 right-6 flex flex-col gap-3 z-30 pointer-events-auto">
          <div className="flex flex-col bg-white rounded-lg shadow-md border border-slate-200 overflow-hidden">
            <button onClick={() => handleZoom(0.2)} className="p-2 hover:bg-slate-100 border-b border-slate-100 text-slate-600"><ZoomIn size={20} /></button>
            <button onClick={() => handleZoom(-0.2)} className="p-2 hover:bg-slate-100 border-b border-slate-100 text-slate-600"><ZoomOut size={20} /></button>
            <button onClick={resetView} className="p-2 hover:bg-slate-100 text-slate-600"><Maximize size={20} /></button>
          </div>
          <button onClick={addNode} className="w-12 h-12 bg-blue-600 text-white rounded-full shadow-lg flex items-center justify-center hover:bg-blue-700 active:scale-95 transition-all" title="新增空白泡泡">
            <Plus size={28} />
          </button>
        </div>

        <button onClick={() => setShowResetConfirm(true)} className="fixed bottom-60 left-6 flex items-center gap-2 px-3 py-2 bg-white text-slate-600 border border-slate-200 rounded-full shadow hover:bg-red-50 hover:text-red-600 transition-all z-30 opacity-70 hover:opacity-100 pointer-events-auto">
          <RotateCcw size={16} /> <span className="font-bold text-xs">重置 / 清空</span>
        </button>

        <div className={`
          fixed bottom-0 left-0 right-0 bg-white shadow-[0_-4px_30px_rgba(0,0,0,0.15)] 
          border-t border-slate-200 p-4 z-40 transition-transform duration-300 ease-out
          flex flex-col gap-3 max-h-[50vh] overflow-y-auto
          ${showEditPanel ? 'translate-y-0' : 'translate-y-[110%]'}
        `}>
          {selectedNode && isEditing ? (
            <>
               <div className="flex justify-between items-center">
                 <div className="flex items-center gap-2 text-slate-500 text-sm font-bold">
                   <Edit3 size={16}/> 編輯名詞
                 </div>
                 <div className="flex items-center gap-2">
                    <button 
                        onClick={branchFromSelected}
                        className="px-3 py-1.5 bg-indigo-50 text-indigo-700 border border-indigo-200 rounded-lg text-xs font-bold hover:bg-indigo-100 flex items-center gap-1 shadow-sm transition-all"
                    >
                        <GitBranch size={14}/> 分支
                    </button>
                    <button onClick={() => setIsEditing(false)} className="text-slate-400 hover:text-slate-600"><X size={20}/></button>
                 </div>
               </div>

               <div className="flex flex-wrap items-center gap-3 bg-slate-50 p-2 rounded-lg">
                   <div className="flex items-center gap-1">
                      {NODE_COLORS.map((c, i) => (
                        <button
                          key={i}
                          onClick={() => { addToHistory(); updateNodeData(selectedNode.id, 'colorIndex', i); }}
                          className={`w-6 h-6 rounded-full border ${c.bg} ${c.border} ${selectedNode.colorIndex === i ? 'ring-2 ring-slate-400 scale-110' : 'hover:scale-110 shadow-sm'}`}
                          title={c.label}
                        />
                      ))}
                   </div>
                   <div className="w-px h-6 bg-slate-300 mx-1 hidden sm:block"></div>
                   <div className="flex items-center bg-white rounded-lg border border-slate-200 p-0.5">
                      {['sm', 'md', 'lg', 'xl'].map((s) => (
                        <button
                          key={s}
                          onClick={() => { addToHistory(); updateNodeData(selectedNode.id, 'size', s); }}
                          className={`px-3 py-1 text-xs rounded-md transition-all ${selectedNode.size === s ? 'bg-slate-800 text-white font-bold shadow' : 'text-slate-500 hover:text-slate-800'}`}
                        >
                          {s === 'sm' ? '小' : s === 'md' ? '中' : s === 'lg' ? '大' : '特大'}
                        </button>
                      ))}
                   </div>
               </div>
               
               <input 
                 type="text" 
                 onFocus={() => addToHistory()}
                 value={selectedNode.text} 
                 onChange={(e) => updateNodeData(selectedNode.id, 'text', e.target.value)}
                 className="text-lg font-bold text-slate-800 border-b border-slate-200 focus:border-blue-500 outline-none pb-1 bg-transparent mt-1"
                 placeholder="輸入名詞..."
               />

               <div className="flex flex-col gap-2 animate-in slide-in-from-left-2 duration-300">
                 <div className="flex items-center gap-1.5 text-xs font-bold text-amber-600">
                   <Sparkles size={12}/> 
                   {suggestions[0]?.mode === 'update' ? '根據箭頭來源建議填入：' : '建議延伸相關名詞：'}
                 </div>
                 <div className="flex flex-wrap gap-2">
                   {suggestions.map((item, idx) => (
                     <button
                       key={idx}
                       onClick={() => applySuggestion(item)}
                       className={`px-3 py-1 border rounded-full text-xs font-medium active:scale-95 transition-all flex items-center gap-1 shadow-sm ${
                         item.mode === 'update' 
                           ? 'bg-purple-50 text-purple-700 border-purple-200 hover:bg-purple-100' 
                           : 'bg-amber-50 text-amber-700 border-amber-200 hover:bg-amber-100'
                       }`}
                     >
                       {item.mode === 'update' ? <Check size={12} strokeWidth={3}/> : <CornerDownRight size={12} strokeWidth={3}/>}
                       {item.term}
                     </button>
                   ))}
                 </div>
               </div>
               
               <div className="relative flex-1 min-h-[80px]">
                 <textarea 
                   value={selectedNode.description || ''} 
                   onFocus={() => addToHistory()}
                   onChange={(e) => updateNodeData(selectedNode.id, 'description', e.target.value)}
                   className="w-full h-full min-h-[100px] p-3 bg-slate-50 rounded-lg border border-slate-200 text-base text-slate-700 leading-relaxed resize-none focus:ring-2 focus:ring-blue-100 outline-none" 
                   placeholder="在這裡輸入詳細筆記..."
                 />
                 <div className="absolute top-2 right-2 bg-white/80 px-2 py-0.5 rounded text-xs text-slate-400 font-bold pointer-events-none">
                    詳細說明
                 </div>
               </div>
            </>
          ) : selectedEdge && isEditing ? (
            <>
               <div className="flex items-start justify-between">
                 <div className="flex items-center gap-3 text-purple-600 text-sm font-bold">
                   <div className="flex items-center gap-1"><Type size={16}/> 編輯連結</div>
                 </div>
                 <button onClick={() => setIsEditing(false)} className="text-slate-400 hover:text-slate-600"><X size={20}/></button>
               </div>

               <div className="flex items-center gap-3 bg-purple-50 p-2 rounded-lg border border-purple-100">
                   <div className="flex items-center gap-1">
                      {LINK_COLORS.map((c, i) => (
                        <button
                          key={i}
                          onClick={() => { addToHistory(); updateEdgeData(selectedEdge.id, 'color', c.hex); }}
                          className={`w-6 h-6 rounded-full border border-slate-200 ${selectedEdge.color === c.hex ? 'ring-2 ring-purple-400 scale-110' : 'hover:scale-110'}`}
                          style={{ backgroundColor: c.hex }}
                          title={c.label}
                        />
                      ))}
                   </div>
                   <button 
                     onClick={() => reverseEdge(selectedEdge.id)}
                     className="px-3 py-1 bg-white hover:bg-purple-50 text-purple-700 border border-purple-200 rounded-md text-xs font-medium flex items-center gap-1 shadow-sm"
                   >
                     <ArrowLeftRight size={14}/> 反轉方向
                   </button>
               </div>

               <p className="text-xs text-slate-400 mt-2">這兩個泡泡之間的關係是？(例如：導致、包含、反對)</p>
               <input 
                 autoFocus
                 type="text" 
                 onFocus={() => addToHistory()}
                 value={selectedEdge.label || ''} 
                 onChange={(e) => updateEdgeData(selectedEdge.id, 'label', e.target.value)}
                 className="text-lg font-bold text-slate-800 border-b-2 border-purple-200 focus:border-purple-500 outline-none pb-1 bg-transparent"
                 placeholder="輸入關係詞..."
               />
            </>
          ) : null}
        </div>
      </div>

      {/* --- Save / Load Modal --- */}
      {showSaveModal && (
        <div className="absolute inset-0 z-50 flex items-center justify-center p-4 bg-black/50 backdrop-blur-sm animate-in fade-in duration-200">
          <div className="bg-white rounded-2xl shadow-2xl max-w-md w-full p-6 scale-100 animate-in zoom-in-95 duration-200 flex flex-col gap-6">
            <div className="flex justify-between items-center border-b border-slate-100 pb-4">
              <h2 className="text-xl font-bold text-slate-800 flex items-center gap-2">
                <Save className="text-blue-500"/>
                存檔管理中心
              </h2>
              <button onClick={() => setShowSaveModal(false)} className="text-slate-400 hover:text-slate-600">
                <X size={24} />
              </button>
            </div>

            <div className="space-y-6">
              {/* 1. Browser Storage */}
              <div className="bg-slate-50 p-4 rounded-xl border border-slate-100">
                <div className="flex items-center gap-2 mb-2">
                  <div className="w-8 h-8 bg-white rounded-full flex items-center justify-center shadow-sm text-green-600">
                    <CheckCircle2 size={18} />
                  </div>
                  <div>
                    <h3 className="font-bold text-slate-700 text-sm">瀏覽器自動存檔</h3>
                    <p className="text-xs text-slate-400">
                      上次儲存：{lastSavedTime ? lastSavedTime.toLocaleTimeString() : '尚未'}
                    </p>
                  </div>
                </div>
                <button 
                  onClick={saveToLocalStorage}
                  className="w-full mt-2 py-2 bg-white border border-slate-200 text-slate-600 text-sm font-bold rounded-lg hover:bg-slate-50 active:scale-95 transition-all"
                >
                  立即手動儲存
                </button>
              </div>

              {/* 2. File Backup */}
              <div className="grid grid-cols-2 gap-4">
                <button 
                  onClick={handleExport}
                  className="flex flex-col items-center justify-center gap-2 p-4 bg-blue-50 hover:bg-blue-100 text-blue-700 rounded-xl transition-colors group"
                >
                  <Download size={24} className="group-hover:scale-110 transition-transform"/>
                  <span className="font-bold text-sm">下載備份檔</span>
                </button>
                <label className="flex flex-col items-center justify-center gap-2 p-4 bg-purple-50 hover:bg-purple-100 text-purple-700 rounded-xl transition-colors cursor-pointer group">
                  <Upload size={24} className="group-hover:scale-110 transition-transform"/>
                  <span className="font-bold text-sm">讀取備份檔</span>
                  <input ref={fileInputRef} type="file" accept=".json" onChange={handleImport} className="hidden" />
                </label>
              </div>

              {/* 3. Text Code Backup (Fallback) */}
              <div className="border-t border-slate-100 pt-4">
                <h3 className="font-bold text-slate-700 text-sm mb-2 flex items-center gap-2">
                  <FileText size={16}/> 存檔文字碼 (備用)
                </h3>
                <div className="flex gap-2 mb-3">
                  <input 
                    readOnly 
                    value={saveCode.substring(0, 20) + '...'} 
                    className="flex-1 bg-slate-100 border-none rounded-lg px-3 py-2 text-xs text-slate-500 font-mono"
                    placeholder="點擊生成代碼..."
                  />
                  <button 
                    onClick={() => { generateSaveCode(); copyToClipboard(); }}
                    className="px-3 py-1.5 bg-slate-800 text-white rounded-lg text-xs font-bold hover:bg-slate-700 flex items-center gap-1"
                  >
                    <Copy size={14}/> 複製
                  </button>
                </div>
                
                <div className="flex gap-2">
                  <input 
                    value={loadCode}
                    onChange={(e) => setLoadCode(e.target.value)}
                    className="flex-1 border border-slate-200 rounded-lg px-3 py-2 text-sm outline-none focus:border-blue-500 transition-colors"
                    placeholder="在此貼上存檔碼..."
                  />
                  <button 
                    onClick={loadFromCode}
                    className="px-4 py-2 bg-blue-600 text-white rounded-lg text-sm font-bold hover:bg-blue-700 transition-colors"
                  >
                    讀取
                  </button>
                </div>
                <p className="text-[10px] text-slate-400 mt-2 text-center">
                  如果無法下載檔案，請複製上方代碼自行保存。
                </p>
              </div>
            </div>
          </div>
        </div>
      )}
    </div>
  );
}


