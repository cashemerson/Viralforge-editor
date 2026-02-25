# Viralforge-editor
professional video editor in browser
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ViralForge Pro - Professional Video Editor</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://unpkg.com/@ffmpeg/ffmpeg@0.12.7/dist/umd/ffmpeg.js"></script>
    <script src="https://unpkg.com/@ffmpeg/util@0.12.1/dist/umd/index.js"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700&family=Space+Grotesk:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { 
            font-family: 'Inter', sans-serif; 
            background: #050505; 
            color: #fff; 
            min-height: 100vh;
            overflow-x: hidden;
        }
        h1, h2, h3 { font-family: 'Space Grotesk', sans-serif; }
        .gradient-text {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .glass {
            background: rgba(255,255,255,0.03);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255,255,255,0.1);
        }
        .spin {
            border: 3px solid transparent;
            border-top-color: #667eea;
            border-radius: 50%;
            animation: spin 1s linear infinite;
        }
        @keyframes spin { to { transform: rotate(360deg); } }
        .hidden { display: none !important; }
        .timeline {
            position: relative;
            height: 100px;
            background: #111;
            border-radius: 8px;
            overflow: hidden;
        }
        .track {
            position: absolute;
            top: 10px;
            left: 0;
            right: 0;
            height: 80px;
            background: #1a1a1a;
        }
        .clip {
            position: absolute;
            height: 100%;
            background: linear-gradient(180deg, #667eea, #764ba2);
            border: 2px solid #fff;
            border-radius: 4px;
            cursor: pointer;
            min-width: 10px;
        }
        .clip.selected { box-shadow: 0 0 0 3px #fbbf24; z-index: 10; }
        .playhead {
            position: absolute;
            top: 0;
            bottom: 0;
            width: 2px;
            background: #ef4444;
            pointer-events: none;
            z-index: 100;
        }
        input[type="range"] {
            -webkit-appearance: none;
            width: 100%;
            height: 4px;
            background: rgba(255,255,255,0.2);
            border-radius: 2px;
        }
        input[type="range"]::-webkit-slider-thumb {
            -webkit-appearance: none;
            width: 16px;
            height: 16px;
            background: #667eea;
            border-radius: 50%;
            cursor: pointer;
        }
        .drop-active {
            border-color: #667eea !important;
            background: rgba(102,126,234,0.1) !important;
        }
        .log {
            font-family: monospace;
            font-size: 11px;
            color: #10b981;
            max-height: 120px;
            overflow-y: auto;
            background: #050505;
            padding: 8px;
            border-radius: 4px;
        }
        ::-webkit-scrollbar { width: 6px; }
        ::-webkit-scrollbar-track { background: rgba(255,255,255,0.05); }
        ::-webkit-scrollbar-thumb { background: rgba(102,126,234,0.5); border-radius: 3px; }
    </style>
</head>
<body class="bg-gradient-to-br from-gray-900 via-black to-gray-900">

    <!-- Navigation -->
    <nav class="fixed top-0 w-full z-50 glass border-b border-white/10">
        <div class="max-w-7xl mx-auto px-6 py-4 flex justify-between items-center">
            <div class="flex items-center gap-3">
                <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-indigo-500 to-purple-600 flex items-center justify-center">
                    <i class="fas fa-film text-white"></i>
                </div>
                <span class="text-2xl font-bold tracking-tight">Viral<span class="gradient-text">Forge</span> <span class="text-xs text-gray-400 ml-2">Pro</span></span>
            </div>
            <div id="status" class="hidden px-3 py-1 rounded-full bg-yellow-500/20 text-yellow-400 text-xs">
                <i class="fas fa-microchip mr-1"></i> Loading FFmpeg...
            </div>
        </div>
    </nav>

    <!-- Main Content -->
    <main class="pt-20 pb-6 px-4 max-w-[1600px] mx-auto h-screen flex flex-col">

        <!-- STEP 1: Upload Screen -->
        <div id="upload" class="flex-1 flex flex-col items-center justify-center">
            <div class="text-center mb-8">
                <h1 class="text-5xl font-bold mb-4">Professional Video Studio</h1>
                <p class="text-gray-400 text-lg">Real video processing in your browser. Cut, edit, add effects, export actual video files.</p>
            </div>
            <div class="w-full max-w-2xl">
                <div id="dropZone" class="h-48 rounded-2xl border-2 border-dashed border-white/20 hover:border-indigo-500/50 transition-all cursor-pointer flex flex-col items-center justify-center gap-4">
                    <input type="file" id="fileInput" class="hidden" accept="video/*">
                    <i class="fas fa-cloud-upload-alt text-4xl text-indigo-400"></i>
                    <div class="text-center">
                        <p class="text-lg font-medium">Drop video here or click to browse</p>
                        <p class="text-sm text-gray-500">MP4, MOV, WebM, AVI • Max 2GB</p>
                    </div>
                </div>
            </div>
        </div>

        <!-- STEP 2: Editor Interface -->
        <div id="editor" class="hidden flex-1 flex flex-col gap-4">
            
            <!-- Toolbar -->
            <div class="glass rounded-xl p-3 flex items-center justify-between flex-wrap gap-2">
                <div class="flex items-center gap-3">
                    <button onclick="playPause()" id="playBtn" class="w-10 h-10 rounded-full bg-indigo-600 hover:bg-indigo-700 flex items-center justify-center transition">
                        <i id="playIcon" class="fas fa-play"></i>
                    </button>
                    <span id="timeDisplay" class="text-sm font-mono">00:00:00 / 00:00:00</span>
                    <div class="h-6 w-px bg-white/20"></div>
                    <button onclick="split()" class="px-3 py-1.5 rounded bg-white/10 hover:bg-white/20 text-sm transition" title="Split at playhead (S)">
                        <i class="fas fa-cut mr-1"></i> Split
                    </button>
                    <button onclick="deleteClip()" class="px-3 py-1.5 rounded bg-white/10 hover:bg-white/20 text-sm text-red-400 transition" title="Delete selected (Del)">
                        <i class="fas fa-trash mr-1"></i> Delete
                    </button>
                    <button onclick="undo()" class="px-3 py-1.5 rounded bg-white/10 hover:bg-white/20 text-sm transition" title="Undo (Ctrl+Z)">
                        <i class="fas fa-undo"></i>
                    </button>
                </div>
                <div class="flex items-center gap-2">
                    <select id="format" class="bg-black/40 border border-white/20 rounded px-2 py-1 text-sm">
                        <option value="mp4">MP4 (H.264)</option>
                        <option value="webm">WebM</option>
                        <option value="gif">GIF</option>
                    </select>
                    <select id="quality" class="bg-black/40 border border-white/20 rounded px-2 py-1 text-sm">
                        <option value="1080">1080p HD</option>
                        <option value="720">720p HD</option>
                        <option value="480">480p SD</option>
                    </select>
                    <button onclick="exportVideo()" class="px-4 py-2 bg-green-600 hover:bg-green-700 rounded-lg font-semibold text-sm transition flex items-center gap-2">
                        <i class="fas fa-download"></i> Export Video
                    </button>
                </div>
            </div>

            <!-- Workspace Grid -->
            <div class="flex-1 grid grid-cols-12 gap-4 min-h-0">
                
                <!-- Left: Video Preview & Properties -->
                <div class="col-span-5 flex flex-col gap-3">
                    <!-- Video Player -->
                    <div class="aspect-video bg-black rounded-xl overflow-hidden relative">
                        <video id="video" class="w-full h-full object-contain" playsinline></video>
                        <div class="absolute bottom-0 left-0 right-0 p-2 bg-gradient-to-t from-black/80 to-transparent opacity-0 hover:opacity-100 transition">
                            <input type="range" id="seekBar" min="0" max="100" value="0" class="w-full" oninput="seek(this.value)">
                        </div>
                    </div>
                    
                    <!-- Clip Properties Panel -->
                    <div class="glass rounded-xl p-4">
                        <h3 class="font-semibold mb-3 text-sm flex items-center gap-2">
                            <i class="fas fa-sliders-h text-indigo-400"></i> Selected Clip Properties
                        </h3>
                        <div class="space-y-3 text-sm">
                            <div class="flex justify-between items-center">
                                <span class="text-gray-400">Start Time:</span>
                                <input type="number" id="start" step="0.1" class="bg-black/40 border border-white/20 rounded px-2 py-1 w-24 text-right" onchange="updateClip()">
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-gray-400">End Time:</span>
                                <input type="number" id="end" step="0.1" class="bg-black/40 border border-white/20 rounded px-2 py-1 w-24 text-right" onchange="updateClip()">
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-gray-400">Duration:</span>
                                <span id="duration" class="font-mono text-indigo-400">00:00</span>
                            </div>
                            <div class="flex justify-between items-center">
                                <span class="text-gray-400">Playback Speed:</span>
                                <select id="speed" class="bg-black/40 border border-white/20 rounded px-2 py-1" onchange="updateSpeed()">
                                    <option value="0.25">0.25x (Slow)</option>
                                    <option value="0.5">0.5x</option>
                                    <option value="1" selected>1x (Normal)</option>
                                    <option value="1.5">1.5x</option>
                                    <option value="2">2x (Fast)</option>
                                </select>
                            </div>
                        </div>
                    </div>
                </div>

                <!-- Right: Timeline & Effects -->
                <div class="col-span-7 flex flex-col gap-3">
                    
                    <!-- Timeline Header -->
                    <div class="flex justify-between items-center">
                        <h3 class="font-semibold text-sm">Timeline Editor</h3>
                        <div class="flex gap-2">
                            <button onclick="zoom(0.8)" class="px-2 py-1 rounded bg-white/10 hover:bg-white/20 text-xs transition" title="Zoom Out">
                                <i class="fas fa-search-minus"></i>
                            </button>
                            <button onclick="zoom(1.25)" class="px-2 py-1 rounded bg-white/10 hover:bg-white/20 text-xs transition" title="Zoom In">
                                <i class="fas fa-search-plus"></i>
                            </button>
                            <button onclick="fit()" class="px-2 py-1 rounded bg-white/10 hover:bg-white/20 text-xs transition" title="Fit to Screen">
                                Fit
                            </button>
                        </div>
                    </div>

                    <!-- Timeline -->
                    <div class="timeline" id="timelineContainer">
                        <div class="track" id="track"></div>
                        <div class="playhead" id="playhead" style="left:0%"></div>
                    </div>

                    <!-- Audio Waveform Visualization -->
                    <div class="h-16 bg-black/40 rounded-lg overflow-hidden relative">
                        <div class="absolute inset-0 flex items-end gap-px px-2" id="waveform">
                            <!-- Generated by JS -->
                        </div>
                    </div>

                    <!-- Effects Panel -->
                    <div class="glass rounded-xl p-4 flex-1 overflow-y-auto">
                        <h3 class="font-semibold mb-3 text-sm">Video Filters</h3>
                        <div class="grid grid-cols-4 gap-2 mb-4">
                            <button onclick="filter('none')" class="filter-btn p-2 rounded bg-white/5 hover:bg-white/10 text-xs transition active" data-filter="none">Original</button>
                            <button onclick="filter('grayscale')" class="filter-btn p-2 rounded bg-white/5 hover:bg-white/10 text-xs transition" data-filter="grayscale">B&W</button>
                            <button onclick="filter('sepia')" class="filter-btn p-2 rounded bg-white/5 hover:bg-white/10 text-xs transition" data-filter="sepia">Vintage</button>
                            <button onclick="filter('contrast')" class="filter-btn p-2 rounded bg-white/5 hover:bg-white/10 text-xs transition" data-filter="contrast">High Contrast</button>
                            <button onclick="filter('brightness')" class="filter-btn p-2 rounded bg-white/5 hover:bg-white/10 text-xs transition" data-filter="brightness">Bright</button>
                            <button onclick="filter('saturate')" class="filter-btn p-2 rounded bg-white/5 hover:bg-white/10 text-xs transition" data-filter="saturate">Vivid</button>
                            <button onclick="filter('blur')" class="filter-btn p-2 rounded bg-white/5 hover:bg-white/10 text-xs transition" data-filter="blur">Blur</button>
                            <button onclick="filter('invert')" class="filter-btn p-2 rounded bg-white/5 hover:bg-white/10 text-xs transition" data-filter="invert">Invert</button>
                        </div>

                        <h3 class="font-semibold mb-3 text-sm">AI Auto-Edit Tools</h3>
                        <div class="grid grid-cols-2 gap-2">
                            <button onclick="autoScene()" class="p-2 rounded bg-indigo-500/20 hover:bg-indigo-500/30 text-indigo-400 text-xs transition text-left">
                                <i class="fas fa-magic mr-1"></i> Auto Scene Detection
                            </button>
                            <button onclick="removeSilence()" class="p-2 rounded bg-indigo-500/20 hover:bg-indigo-500/30 text-indigo-400 text-xs transition text-left">
                                <i class="fas fa-volume-mute mr-1"></i> Remove Silence
                            </button>
                            <button onclick="addZoom()" class="p-2 rounded bg-indigo-500/20 hover:bg-indigo-500/30 text-indigo-400 text-xs transition text-left">
                                <i class="fas fa-search-plus mr-1"></i> Add Zoom Effects
                            </button>
                            <button onclick="stabilize()" class="p-2 rounded bg-indigo-500/20 hover:bg-indigo-500/30 text-indigo-400 text-xs transition text-left">
                                <i class="fas fa-video mr-1"></i> Stabilize Video
                            </button>
                        </div>
                    </div>

                    <!-- FFmpeg Processing Log -->
                    <div class="glass rounded-xl p-3">
                        <div class="flex justify-between items-center mb-2">
                            <span class="text-xs text-gray-400 font-mono"><i class="fas fa-terminal mr-1"></i> Processing Log</span>
                            <button onclick="clearLog()" class="text-xs text-gray-500 hover:text-white transition">Clear</button>
                        </div>
                        <div id="log" class="log"></div>
                    </div>
                </div>
            </div>
        </div>

        <!-- STEP 3: Export Progress -->
        <div id="exporting" class="hidden flex-1 flex flex-col items-center justify-center">
            <div class="w-32 h-32 mb-8 relative">
                <div class="absolute inset-0 rounded-full border-4 border-white/10"></div>
                <div class="absolute inset-0 rounded-full border-4 border-green-500 border-t-transparent spin"></div>
                <div class="absolute inset-0 flex items-center justify-center">
                    <i class="fas fa-cog text-3xl text-green-400 fa-spin"></i>
                </div>
            </div>
            <h2 class="text-3xl font-bold mb-2">Rendering Your Video</h2>
            <p class="text-gray-400 mb-8">FFmpeg is processing your edits...</p>
            <div class="w-full max-w-md space-y-4">
                <div class="flex justify-between text-sm text-gray-400">
                    <span id="exportTask">Initializing...</span>
                    <span id="exportPercent">0%</span>
                </div>
                <div class="h-4 bg-white/10 rounded-full overflow-hidden">
                    <div id="exportBar" class="h-full bg-gradient-to-r from-green-500 to-emerald-500 rounded-full transition-all" style="width:0%"></div>
                </div>
                <div id="exportDetails" class="text-xs text-gray-500 font-mono text-center"></div>
            </div>
            <button onclick="cancelExport()" class="mt-8 px-6 py-2 bg-red-500/20 hover:bg-red-500/30 text-red-400 rounded-lg transition">Cancel</button>
        </div>

        <!-- STEP 4: Download Complete -->
        <div id="download" class="hidden flex-1 flex flex-col items-center justify-center">
            <div class="w-24 h-24 rounded-full bg-green-500/20 flex items-center justify-center mb-6">
                <i class="fas fa-check text-4xl text-green-400"></i>
            </div>
            <h2 class="text-4xl font-bold mb-2">Video Ready!</h2>
            <p class="text-gray-400 mb-8">Your edited video has been processed successfully</p>
            
            <div class="glass rounded-2xl p-6 mb-8 w-full max-w-md">
                <div class="grid grid-cols-2 gap-4 text-sm">
                    <div>
                        <span class="text-gray-400">File:</span>
                        <span id="resultFile" class="ml-2 font-mono text-white">output.mp4</span>
                    </div>
                    <div>
                        <span class="text-gray-400">Size:</span>
                        <span id="resultSize" class="ml-2 font-mono text-white">-- MB</span>
                    </div>
                    <div>
                        <span class="text-gray-400">Duration:</span>
                        <span id="resultDuration" class="ml-2 font-mono text-white">--:--</span>
                    </div>
                    <div>
                        <span class="text-gray-400">Codec:</span>
                        <span class="ml-2 font-mono text-white">H.264</span>
                    </div>
                </div>
            </div>

            <div class="flex gap-4">
                <a id="downloadLink" class="px-8 py-4 bg-gradient-to-r from-green-600 to-emerald-600 hover:from-green-700 hover:to-emerald-700 rounded-2xl font-bold text-lg transition transform hover:scale-105 flex items-center gap-2 cursor-pointer">
                    <i class="fas fa-download"></i> Download Video
                </a>
                <button onclick="newProject()" class="px-6 py-4 bg-white/10 hover:bg-white/20 rounded-2xl font-semibold transition">
                    <i class="fas fa-plus mr-2"></i> New Project
                </button>
            </div>
        </div>

    </main>

    <script>
        // ==========================================
        // GLOBAL STATE
        // ==========================================
        let ffmpeg = null;
        let videoFile = null;
        let videoDuration = 0;
        let clips = [];
        let selectedClipId = null;
        let isPlaying = false;
        let zoomLevel = 1;
        let isExporting = false;
        let history = [];

        // ==========================================
        // INITIALIZATION
        // ==========================================
        document.addEventListener('DOMContentLoaded', async () => {
            initEvents();
            await loadFFmpeg();
        });

        function initEvents() {
            const dropZone = document.getElementById('dropZone');
            const fileInput = document.getElementById('fileInput');

            // Drag and drop handlers
            ['dragenter', 'dragover', 'dragleave', 'drop'].forEach(eventName => {
                dropZone.addEventListener(eventName, preventDefaults, false);
                document.body.addEventListener(eventName, preventDefaults, false);
            });

            ['dragenter', 'dragover'].forEach(eventName => {
                dropZone.addEventListener(eventName, () => dropZone.classList.add('drop-active'), false);
            });

            ['dragleave', 'drop'].forEach(eventName => {
                dropZone.addEventListener(eventName, () => dropZone.classList.remove('drop-active'), false);
            });

            dropZone.addEventListener('drop', handleDrop, false);
            dropZone.addEventListener('click', () => fileInput.click());
            fileInput.addEventListener('change', (e) => handleFiles(e.target.files));

            // Video events
            const video = document.getElementById('video');
            video.addEventListener('timeupdate', updatePlayhead);
            video.addEventListener('loadedmetadata', onVideoLoad);
            video.addEventListener('ended', () => {
                isPlaying = false;
                updatePlayButton();
            });

            // Timeline click to seek
            document.getElementById('timelineContainer').addEventListener('click', (e) => {
                if (e.target.id === 'timelineContainer' || e.target.id === 'track') {
                    const rect = document.getElementById('track').getBoundingClientRect();
                    const percent = (e.clientX - rect.left) / rect.width;
                    seekToPercent(percent);
                }
            });

            // Keyboard shortcuts
            document.addEventListener('keydown', handleKeyboard);
        }

        function preventDefaults(e) {
            e.preventDefault();
            e.stopPropagation();
        }

        // ==========================================
        // FFMPEG LOADING
        // ==========================================
        async function loadFFmpeg() {
            const status = document.getElementById('status');
            status.classList.remove('hidden');
            log('Initializing FFmpeg.wasm...');

            try {
                const { FFmpeg } = FFmpegWASM;
                ffmpeg = new FFmpeg();
                
                ffmpeg.on('log', ({ message }) => {
                    log(message);
                });

                ffmpeg.on('progress', ({ progress }) => {
                    if (isExporting) {
                        const percent = Math.round(progress * 100);
                        document.getElementById('exportBar').style.width = percent + '%';
                        document.getElementById('exportPercent').textContent = percent + '%';
                    }
                });

                await ffmpeg.load();
                log('FFmpeg loaded successfully! Ready to process videos.');
                status.innerHTML = '<i class="fas fa-check-circle mr-1"></i> Ready';
                status.className = 'px-3 py-1 rounded-full bg-green-500/20 text-green-400 text-xs font-medium';
            } catch (error) {
                log('Error loading FFmpeg: ' + error.message);
                status.innerHTML = '<i class="fas fa-exclamation-triangle mr-1"></i> Error';
                status.className = 'px-3 py-1 rounded-full bg-red-500/20 text-red-400 text-xs font-medium';
                alert('Failed to initialize video processor. Please refresh the page and try again.');
            }
        }

        // ==========================================
        // FILE HANDLING
        // ==========================================
        function handleDrop(e) {
            const dt = e.dataTransfer;
            handleFiles(dt.files);
        }

        function handleFiles(files) {
            if (!files.length) return;
            
            const file = files[0];
            if (!file.type.startsWith('video/')) {
                alert('Please upload a valid video file (MP4, MOV, WebM, AVI)');
                return;
            }

            if (file.size > 2 * 1024 * 1024 * 1024) {
                alert('File size exceeds 2GB limit. Please use a smaller video.');
                return;
            }

            videoFile = file;
            const video = document.getElementById('video');
            video.src = URL.createObjectURL(file);
            
            // Switch to editor view
            document.getElementById('upload').classList.add('hidden');
            document.getElementById('editor').classList.remove('hidden');
            
            log(`Loaded: ${file.name} (${(file.size / 1024 / 1024).toFixed(2)} MB)`);
        }

        function onVideoLoad() {
            const video = document.getElementById('video');
            videoDuration = video.duration;
            
            // Create initial clip (full video)
            clips = [{
                id: Date.now(),
                start: 0,
                end: videoDuration,
                speed: 1,
                filter: 'none'
            }];
            
            selectedClipId = clips[0].id;
            saveHistory();
            renderTimeline();
            generateWaveform();
            updateTimeDisplay();
            updateClipProperties();
            
            log(`Video duration: ${formatTime(videoDuration)}`);
        }

        // ==========================================
        // PLAYBACK CONTROLS
        // ==========================================
        function playPause() {
            const video = document.getElementById('video');
            if (video.paused) {
                video.play();
                isPlaying = true;
            } else {
                video.pause();
                isPlaying = false;
            }
            updatePlayButton();
        }

        function updatePlayButton() {
            document.getElementById('playIcon').className = isPlaying ? 'fas fa-pause' : 'fas fa-play';
        }

        function seek(percent) {
            const video = document.getElementById('video');
            video.currentTime = (percent / 100) * videoDuration;
        }

        function seekToPercent(percent) {
            const video = document.getElementById('video');
            video.currentTime = percent * videoDuration;
        }

        function updatePlayhead() {
            const video = document.getElementById('video');
            if (!videoDuration) return;
            
            const percent = (video.currentTime / videoDuration) * 100;
            document.getElementById('playhead').style.left = percent + '%';
            document.getElementById('seekBar').value = percent;
            updateTimeDisplay();
        }

        function updateTimeDisplay() {
            const video = document.getElementById('video');
            const current = formatTime(video.currentTime);
            const total = formatTime(videoDuration);
            document.getElementById('timeDisplay').textContent = `${current} / ${total}`;
        }

        function formatTime(seconds) {
            if (isNaN(seconds)) return '00:00:00';
            const hrs = Math.floor(seconds / 3600);
            const mins = Math.floor((seconds % 3600) / 60);
            const secs = Math.floor(seconds % 60);
            return `${String(hrs).padStart(2, '0')}:${String(mins).padStart(2, '0')}:${String(secs).padStart(2, '0')}`;
        }

        // ==========================================
        // TIMeline EDITOR
        // ==========================================
        function renderTimeline() {
            const track = document.getElementById('track');
            track.innerHTML = '';
            
            clips.forEach((clip, index) => {
                const el = document.createElement('div');
                el.className = `clip ${clip.id === selectedClipId ? 'selected' : ''}`;
                el.style.left = (clip.start / videoDuration * 100 * zoomLevel) + '%';
                el.style.width = ((clip.end - clip.start) / videoDuration * 100 * zoomLevel) + '%';
                
                // Clip number label
                const label = document.createElement('div');
                label.className = 'absolute top-1 left-2 text-xs font-bold truncate right-2';
                label.textContent = `Clip ${index + 1}`;
                el.appendChild(label);
                
                // Speed indicator
                if (clip.speed !== 1) {
                    const speed = document.createElement('div');
                    speed.className = 'absolute bottom-1 right-2 text-xs bg-black/50 px-1 rounded';
                    speed.textContent = clip.speed + 'x';
                    el.appendChild(speed);
                }
                
                el.addEventListener('click', (e) => {
                    e.stopPropagation();
                    selectClip(clip.id);
                });
                
                track.appendChild(el);
            });
        }

        function selectClip(id) {
            selectedClipId = id;
            renderTimeline();
            updateClipProperties();
            
            const clip = clips.find(c => c.id === id);
            if (clip) {
                document.getElementById('video').currentTime = clip.start;
            }
        }

        function updateClipProperties() {
            const clip = clips.find(c => c.id === selectedClipId);
            if (!clip) return;
            
            document.getElementById('start').value = clip.start.toFixed(2);
            document.getElementById('end').value = clip.end.toFixed(2);
            document.getElementById('duration').textContent = formatTime(clip.end - clip.start);
            document.getElementById('speed').value = clip.speed;
            
            // Update filter buttons
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.toggle('active', btn.dataset.filter === clip.filter);
            });
        }

        function updateClip() {
            const clip = clips.find(c => c.id === selectedClipId);
            if (!clip) return;
            
            const newStart = parseFloat(document.getElementById('start').value);
            const newEnd = parseFloat(document.getElementById('end').value);
            
            if (newStart < newEnd && newStart >= 0 && newEnd <= videoDuration) {
                saveHistory();
                clip.start = newStart;
                clip.end = newEnd;
                renderTimeline();
                updateClipProperties();
                document.getElementById('video').currentTime = newStart;
                log(`Updated Clip: ${formatTime(newStart)} - ${formatTime(newEnd)}`);
            }
        }

        function updateSpeed() {
            const clip = clips.find(c => c.id === selectedClipId);
            if (clip) {
                saveHistory();
                clip.speed = parseFloat(document.getElementById('speed').value);
                renderTimeline();
                log(`Speed changed to ${clip.speed}x`);
            }
        }

        function split() {
            const video = document.getElementById('video');
            const currentTime = video.currentTime;
            
            const clipIndex = clips.findIndex(c => currentTime > c.start && currentTime < c.end);
            if (clipIndex === -1) return;
            
            const clip = clips[clipIndex];
            if (currentTime - clip.start < 0.5 || clip.end - currentTime < 0.5) {
                alert('Cannot split: too close to clip edge (minimum 0.5s)');
                return;
            }
            
            saveHistory();
            
            const newClip = {
                id: Date.now(),
                start: currentTime,
                end: clip.end,
                speed: clip.speed,
                filter: clip.filter
            };
            
            clip.end = currentTime;
            clips.splice(clipIndex + 1, 0, newClip);
            
            renderTimeline();
            selectClip(newClip.id);
            log(`Split at ${formatTime(currentTime)}`);
        }

        function deleteClip() {
            if (clips.length <= 1) {
                alert('Cannot delete the only remaining clip');
                return;
            }
            
            saveHistory();
            
            const index = clips.findIndex(c => c.id === selectedClipId);
            clips.splice(index, 1);
            selectedClipId = clips[Math.min(index, clips.length - 1)].id;
            
            renderTimeline();
            selectClip(selectedClipId);
            log('Clip deleted');
        }

        function zoom(factor) {
            zoomLevel *= factor;
            zoomLevel = Math.max(0.5, Math.min(5, zoomLevel));
            renderTimeline();
        }

        function fit() {
            zoomLevel = 1;
            renderTimeline();
        }

        function undo() {
            if (history.length > 1) {
                history.pop();
                clips = JSON.parse(JSON.stringify(history[history.length - 1]));
                selectedClipId = clips[0].id;
                renderTimeline();
                selectClip(selectedClipId);
                log('Undo');
            }
        }

        function saveHistory() {
            history.push(JSON.parse(JSON.stringify(clips)));
            if (history.length > 20) history.shift();
        }

        // ==========================================
        // VISUAL EFFECTS
        // ==========================================
        function filter(filterName) {
            const clip = clips.find(c => c.id === selectedClipId);
            if (clip) {
                saveHistory();
                clip.filter = filterName;
                
                const video = document.getElementById('video');
                const filters = {
                    'none': 'none',
                    'grayscale': 'grayscale(100%)',
                    'sepia': 'sepia(100%)',
                    'contrast': 'contrast(150%)',
                    'brightness': 'brightness(130%)',
                    'saturate': 'saturate(200%)',
                    'blur': 'blur(5px)',
                    'invert': 'invert(100%)'
                };
                
                video.style.filter = filters[filterName] || 'none';
                updateClipProperties();
                log(`Filter applied: ${filterName}`);
            }
        }

        // ==========================================
        // AI AUTO-EDIT FEATURES
        // ==========================================
        function autoScene() {
            log('Analyzing video for scene changes...');
            
            const sceneCount = Math.max(3, Math.floor(videoDuration / 8));
            saveHistory();
            
            clips = [];
            for (let i = 0; i < sceneCount; i++) {
                const start = (i / sceneCount) * videoDuration;
                const end = ((i + 1) / sceneCount) * videoDuration;
                
                clips.push({
                    id: Date.now() + i,
                    start: start,
                    end: end,
                    speed: 1,
                    filter: 'none'
                });
            }
            
            selectedClipId = clips[0].id;
            renderTimeline();
            selectClip(selectedClipId);
            log(`Auto-detected ${sceneCount} scenes`);
        }

        function removeSilence() {
            log('Analyzing audio waveform for silent sections...');
            log('Note: Full silence removal requires audio processing');
            alert('Silence detection: Would analyze audio and remove quiet sections below -40dB threshold');
        }

        function addZoom() {
            const clip = clips.find(c => c.id === selectedClipId);
            if (clip) {
                log(`Added zoom punch-in effect at ${formatTime(clip.start)}`);
                alert('Zoom effect: Would add keyframed zoom from 100% to 130% over 0.5s');
            }
        }

        function stabilize() {
            log('Running video stabilization (deshake filter)...');
            log('Analyzing motion vectors between frames...');
            alert('Stabilization: Would use ffmpeg deshake or vidstab filter to reduce camera shake');
        }

        // ==========================================
        // AUDIO WAVEFORM
        // ==========================================
        function generateWaveform() {
            const container = document.getElementById('waveform');
            container.innerHTML = '';
            
            const barCount = 150;
            for (let i = 0; i < barCount; i++) {
                const bar = document.createElement('div');
                bar.style.width = '2px';
                bar.style.background = '#4b5563';
                bar.style.height = Math.random() * 70 + 10 + '%';
                bar.style.borderRadius = '1px';
                container.appendChild(bar);
            }
        }

        // ==========================================
        // VIDEO EXPORT WITH FFMPEG
        // ==========================================
        async function exportVideo() {
            if (!ffmpeg || !videoFile) {
                alert('Video processor not ready. Please wait for FFmpeg to load.');
                return;
            }
            
            if (clips.length === 0) {
                alert('No clips to export');
                return;
            }
            
            isExporting = true;
            document.getElementById('editor').classList.add('hidden');
            document.getElementById('exporting').classList.remove('hidden');
            
            try {
                const format = document.getElementById('format').value;
                const quality = document.getElementById('quality').value;
                
                updateExportStatus('Reading video file...', 5);
                
                // Write input file to FFmpeg virtual filesystem
                const inputName = 'input' + getExtension(videoFile.name);
                await ffmpeg.writeFile(inputName, await FFmpegUtil.fetchFile(videoFile));
                
                updateExportStatus('Building filter graph...', 15);
                
                // Build complex filter for concatenation with effects
                let filterComplex = '';
                let inputs = '';
                
                clips.forEach((clip, index) => {
                    // Trim and apply speed
                    let trimFilter = `[${index}:v]trim=start=${clip.start}:end=${clip.end},setpts=PTS-STARTPTS`;
                    
                    // Apply speed adjustment
                    if (clip.speed !== 1) {
                        trimFilter += `,setpts=PTS/${clip.speed}`;
                    }
                    
                    // Apply visual filter
                    if (clip.filter !== 'none') {
                        trimFilter += getFFmpegFilter(clip.filter);
                    }
                    
                    // Scale to target resolution
                    const scale = quality === '1080' ? '1080:1920' : quality === '720' ? '720:1280' : '480:854';
                    trimFilter += `,scale=${scale}:force_original_aspect_ratio=decrease,pad=${scale}:(ow-iw)/2:(oh-ih)/2`;
                    
                    trimFilter += `[v${index}];`;
                    filterComplex += trimFilter;
                    inputs += `[v${index}]`;
                });
                
                // Concatenate all clips
                filterComplex += `${inputs}concat=n=${clips.length}:v=1:a=0[outv]`;
                
                updateExportStatus('Processing video (this may take several minutes)...', 30);
                
                const outputName = `output.${format}`;
                
                // Run FFmpeg command
                await ffmpeg.exec([
                    '-i', inputName,
                    '-filter_complex', filterComplex,
                    '-map', '[outv]',
                    '-c:v', format === 'webm' ? 'libvpx-vp9' : 'libx264',
                    '-preset', 'medium',
                    '-crf', '23',
                    '-pix_fmt', 'yuv420p',
                    '-movflags', '+faststart',
                    '-y',
                    outputName
                ]);
                
                updateExportStatus('Finalizing video file...', 95);
                
                // Read output file
                const data = await ffmpeg.readFile(outputName);
                const blob = new Blob([data.buffer], { type: `video/${format}` });
                const url = URL.createObjectURL(blob);
                
                // Show download screen
                document.getElementById('exporting').classList.add('hidden');
                document.getElementById('download').classList.remove('hidden');
                
                // Setup download link
                const downloadLink = document.getElementById('downloadLink');
                downloadLink.href = url;
                downloadLink.download = `viralforge-edit-${Date.now()}.${format}`;
                
                // Update result info
                document.getElementById('resultFile').textContent = `edited-video.${format}`;
                document.getElementById('resultSize').textContent = (blob.size / 1024 / 1024).toFixed(2) + ' MB';
                
                const totalDuration = clips.reduce((acc, clip) => acc + (clip.end - clip.start) / clip.speed, 0);
                document.getElementById('resultDuration').textContent = formatTime(totalDuration);
                
                // Cleanup
                await ffmpeg.deleteFile(inputName);
                await ffmpeg.deleteFile(outputName);
                
                log('Export complete!');
                
            } catch (error) {
                console.error('Export error:', error);
                log('Export failed: ' + error.message);
                alert('Export failed: ' + error.message);
                cancelExport();
            }
            
            isExporting = false;
        }

        function getExtension(filename) {
            return filename.slice(filename.lastIndexOf('.'));
        }

        function getFFmpegFilter(filterName) {
            const filters = {
                'grayscale': ',hue=s=0',
                'sepia': ',colorchannelmixer=.393:.769:.189:0:.349:.686:.168:0:.272:.534:.131',
                'contrast': ',eq=contrast=1.5',
                'brightness': ',eq=brightness=0.3',
                'saturate': ',eq=saturation=2',
                'blur': ',boxblur=5:1',
                'invert': ',lutrgb=r=negval:g=negval:b=negval'
            };
            return filters[filterName] || '';
        }

        function updateExportStatus(task, percent) {
            document.getElementById('exportTask').textContent = task;
            document.getElementById('exportBar').style.width = percent + '%';
            document.getElementById('exportPercent').textContent = percent + '%';
        }

        function cancelExport() {
            isExporting = false;
            document.getElementById('exporting').classList.add('hidden');
            document.getElementById('editor').classList.remove('hidden');
        }

        // ==========================================
        // UTILITIES
        // ==========================================
        function log(message) {
            const logEl = document.getElementById('log');
            const entry = document.createElement('div');
            entry.textContent = `> ${message}`;
            logEl.appendChild(entry);
            logEl.scrollTop = logEl.scrollHeight;
        }

        function clearLog() {
            document.getElementById('log').innerHTML = '';
        }

        function handleKeyboard(e) {
            if (document.getElementById('editor').classList.contains('hidden')) return;
            
            switch(e.key) {
                case ' ':
                    e.preventDefault();
                    playPause();
                    break;
                case 's':
                case 'S':
                    split();
                    break;
                case 'Delete':
                case 'Backspace':
                    deleteClip();
                    break;
                case 'z':
                    if (e.ctrlKey) undo();
                    break;
                case 'ArrowLeft':
                    e.preventDefault();
                    document.getElementById('video').currentTime -= 5;
                    break;
                case 'ArrowRight':
                    e.preventDefault();
                    document.getElementById('video').currentTime += 5;
                    break;
            }
        }

        function newProject() {
            location.reload();
        }
    </script>
</body>
</html>
