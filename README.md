# Grupo2trabajo
<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Comparativo PGD: Colán • Tambogrande • Castilla | Gestión Pública</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Chart.js para gráficos interactivos -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3/dist/chart.umd.min.js"></script>
  <!-- Google Fonts: Plus Jakarta Sans & Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            display: ['Plus Jakarta Sans', 'sans-serif'],
          },
          colors: {
            navy: {
              900: '#0F2942',
              800: '#1E3A5F',
              700: '#2A4D7A',
            },
            colan: {
              DEFAULT: '#2563EB',
              light: '#EFF6FF',
              border: '#BFDBFE',
              dark: '#1D4ED8',
            },
            tambo: {
              DEFAULT: '#0D9488',
              light: '#F0FDFA',
              border: '#99F6E4',
              dark: '#0F766E',
            },
            castilla: {
              DEFAULT: '#4F46E5',
              light: '#EEF2FF',
              border: '#C7D2FE',
              dark: '#4338CA',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Estilos base para legibilidad en proyector y transiciones tipo diapositiva */
    html, body {
      background-color: #F8FAFC;
      color: #0F172A;
      scroll-behavior: smooth;
    }

    .slide-panel {
      animation: fadeSlideIn 0.35s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    @keyframes fadeSlideIn {
      from {
        opacity: 0;
        transform: translateY(10px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    /* Comportamiento del filtro global de municipalidad */
    body[data-filter="colan"] .muni-card[data-muni="tambogrande"],
    body[data-filter="colan"] .muni-card[data-muni="castilla"],
    body[data-filter="tambogrande"] .muni-card[data-muni="colan"],
    body[data-filter="tambogrande"] .muni-card[data-muni="castilla"],
    body[data-filter="castilla"] .muni-card[data-muni="colan"],
    body[data-filter="castilla"] .muni-card[data-muni="tambogrande"] {
      opacity: 0.32;
      filter: grayscale(65%);
      transform: scale(0.99);
      transition: all 0.25s ease;
    }

    body[data-filter="colan"] .muni-card[data-muni="colan"],
    body[data-filter="tambogrande"] .muni-card[data-muni="tambogrande"],
    body[data-filter="castilla"] .muni-card[data-muni="castilla"] {
      box-shadow: 0 12px 28px -6px rgba(15, 41, 66, 0.14);
      transform: translateY(-2px);
      transition: all 0.25s ease;
    }

    /* Resaltado de columnas en tablas */
    body[data-filter="colan"] .muni-col[data-muni="tambogrande"],
    body[data-filter="colan"] .muni-col[data-muni="castilla"],
    body[data-filter="tambogrande"] .muni-col[data-muni="colan"],
    body[data-filter="tambogrande"] .muni-col[data-muni="castilla"],
    body[data-filter="castilla"] .muni-col[data-muni="colan"],
    body[data-filter="castilla"] .muni-col[data-muni="tambogrande"] {
      opacity: 0.35;
      background-color: #F1F5F9;
      transition: all 0.25s ease;
    }

    /* Resaltado por carril en el Diagrama BPMN Swimlane (Punto 6) */
    #bpmnViewport[data-lane-focus="usuaria"] .bpmn-lane:not([data-lane="usuaria"]),
    #bpmnViewport[data-lane-focus="gerencia"] .bpmn-lane:not([data-lane="gerencia"]),
    #bpmnViewport[data-lane-focus="gaf"] .bpmn-lane:not([data-lane="gaf"]),
    #bpmnViewport[data-lane-focus="logistica"] .bpmn-lane:not([data-lane="logistica"]),
    #bpmnViewport[data-lane-focus="presupuesto"] .bpmn-lane:not([data-lane="presupuesto"]) {
      opacity: 0.22;
      transition: opacity 0.25s ease;
    }
    #bpmnViewport .bpmn-lane {
      transition: opacity 0.25s ease;
    }

    /* Scrollbar sutil */
    ::-webkit-scrollbar {
      width: 7px;
      height: 7px;
    }
    ::-webkit-scrollbar-track {
      background: #F1F5F9;
    }
    ::-webkit-scrollbar-thumb {
      background: #CBD5E1;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #94A3B8;
    }
  </style>
</head>
<body data-filter="all" class="min-h-screen flex flex-col font-sans antialiased selection:bg-navy-900 selection:text-white">

  <!-- ==================== BARRA SUPERIOR FIJA (HEADER INSTITUCIONAL) ==================== -->
  <header class="sticky top-0 z-50 bg-navy-900 text-white shadow-lg border-b border-white/10">
    <div class="max-w-[1440px] mx-auto px-4 sm:px-6 lg:px-8">
      <!-- Fila Superior: Identidad del Curso + Filtro Global + Controles de Exposición -->
      <div class="flex flex-wrap items-center justify-between gap-3 py-3 border-b border-white/10">
        <!-- Título Institucional -->
        <div class="flex items-center gap-3">
          <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-teal-500 to-blue-600 flex items-center justify-center shadow-inner shrink-0">
            <!-- Icono institucional -->
            <svg class="w-6 h-6 text-white" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 21h18M3 10h18M5 6l7-3 7 3M4 10v11m16-11v11M8 14v3m4-3v3m4-3v3"/>
            </svg>
          </div>
          <div>
            <div class="flex items-center gap-2">
              <span class="text-[11px] font-semibold uppercase tracking-wider text-teal-300 bg-teal-950/70 border border-teal-500/30 px-2 py-0.5 rounded-full">
                Sistemas de Aplicación Gerencial • Gestión Pública
              </span>
            </div>
            <h1 class="font-display font-bold text-sm sm:text-base lg:text-lg text-white leading-tight mt-0.5">
              Comparativo PGD: <span class="text-blue-300">Colán</span> • <span class="text-teal-300">Tambogrande</span> • <span class="text-indigo-300">Castilla</span>
            </h1>
          </div>
        </div>

        <!-- Controles de Exposición & Filtro Global -->
        <div class="flex flex-wrap items-center gap-2 sm:gap-3">
          <!-- Filtro Global de Municipalidad -->
          <div class="flex items-center bg-navy-800/90 p-1 rounded-xl border border-white/10 text-xs" role="group" aria-label="Filtro global de municipalidad">
            <span class="hidden xl:inline-block text-slate-300 font-medium px-2">Enfocar:</span>
            <button type="button" data-filter-btn="all" onclick="setGlobalFilter('all')"
              class="filter-btn px-2.5 py-1.5 rounded-lg font-semibold transition-all bg-white text-navy-900 shadow-sm">
              Todas
            </button>
            <button type="button" data-filter-btn="colan" onclick="setGlobalFilter('colan')"
              class="filter-btn px-2.5 py-1.5 rounded-lg font-semibold transition-all text-blue-200 hover:text-white flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-blue-400"></span>Colán
            </button>
            <button type="button" data-filter-btn="tambogrande" onclick="setGlobalFilter('tambogrande')"
              class="filter-btn px-2.5 py-1.5 rounded-lg font-semibold transition-all text-teal-200 hover:text-white flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-teal-400"></span>Tambogrande
            </button>
            <button type="button" data-filter-btn="castilla" onclick="setGlobalFilter('castilla')"
              class="filter-btn px-2.5 py-1.5 rounded-lg font-semibold transition-all text-indigo-200 hover:text-white flex items-center gap-1.5">
              <span class="w-2 h-2 rounded-full bg-indigo-400"></span>Castilla
            </button>
          </div>

          <!-- Navegación Anterior / Siguiente + Indicador de Lámina -->
          <div class="flex items-center gap-1.5 bg-navy-800 p-1 rounded-xl border border-white/10">
            <button type="button" id="btnPrev" onclick="prevSlide()" title="Diapositiva anterior (Flecha Izquierda)"
              class="px-2.5 py-1.5 rounded-lg text-xs font-semibold text-white hover:bg-white/10 disabled:opacity-40 disabled:pointer-events-none transition flex items-center gap-1">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M15 19l-7-7 7-7"/></svg>
              <span class="hidden sm:inline">Anterior</span>
            </button>
            <span id="slideCounter" class="px-2.5 py-1 rounded-lg bg-navy-900 text-amber-300 font-display font-bold text-xs tracking-wide border border-amber-400/30">
              1 / 8
            </span>
            <button type="button" id="btnNext" onclick="nextSlide()" title="Diapositiva siguiente (Flecha Derecha)"
              class="px-2.5 py-1.5 rounded-lg text-xs font-semibold text-white hover:bg-white/10 disabled:opacity-40 disabled:pointer-events-none transition flex items-center gap-1">
              <span class="hidden sm:inline">Siguiente</span>
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 5l7 7-7 7"/></svg>
            </button>
          </div>

          <!-- Botón Pantalla Completa -->
          <button type="button" onclick="toggleFullscreen()" title="Modo Pantalla Completa para Proyector"
      <!-- Fila Inferior: Pestañas de los 8 Módulos / Diapositivas (Inicio + Puntos 1 al 7) -->
      <nav class="flex items-center gap-1.5 overflow-x-auto py-2 no-scrollbar" aria-label="Módulos de la presentación">
        <button type="button" data-slide-tab="0" onclick="goToSlide(0)"
          class="slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-teal-600 text-white shadow">
          Inicio
        </button>
        <button type="button" data-slide-tab="1" onclick="goToSlide(1)"
          class="slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-300 hover:text-white hover:bg-white/10 transition-all">
          1. Hardware
        </button>
        <button type="button" data-slide-tab="2" onclick="goToSlide(2)"
          class="slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-300 hover:text-white hover:bg-white/10 transition-all">
          2. Software
        </button>
        <button type="button" data-slide-tab="3" onclick="goToSlide(3)"
          class="slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-300 hover:text-white hover:bg-white/10 transition-all">
          3. Gestión Admin.
        </button>
        <button type="button" data-slide-tab="4" onclick="goToSlide(4)"
          class="slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-300 hover:text-white hover:bg-white/10 transition-all">
          4. Diagnóstico FODA
        </button>
        <button type="button" data-slide-tab="5" onclick="goToSlide(5)"
          class="slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-300 hover:text-white hover:bg-white/10 transition-all">
          5. Brechas y Propuestas
        </button>
        <button type="button" data-slide-tab="6" onclick="goToSlide(6)"
          class="slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-300 hover:text-white hover:bg-white/10 transition-all">
          6. Diagrama de flujo
        </button>
        <button type="button" data-slide-tab="7" onclick="goToSlide(7)"
          class="slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-300 hover:text-white hover:bg-white/10 transition-all">
          7. Aplicación web
        </button>
      </nav>
    </div>
  </header>

  <!-- ==================== CONTENEDOR PRINCIPAL DE DIAPOSITIVAS ==================== -->
  <main class="flex-1 max-w-[1440px] w-full mx-auto px-4 sm:px-6 lg:px-8 py-6 sm:py-8">

    <!-- ============================================================================
         MÓDULO 0: INICIO Y RESUMEN EJECUTIVO
         ============================================================================ -->
    <section id="slide-0" class="slide-panel space-y-6">
      <!-- Hero Ejecutivo -->
      <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-navy-900 via-navy-800 to-slate-900 text-white p-6 sm:p-10 shadow-xl border border-slate-700/60">
        <div class="absolute -right-20 -top-20 w-80 h-80 rounded-full bg-teal-500/10 blur-3xl pointer-events-none"></div>
        <div class="absolute -left-20 -bottom-20 w-80 h-80 rounded-full bg-blue-500/10 blur-3xl pointer-events-none"></div>

        <div class="relative z-10 max-w-4xl space-y-4">
          <div class="inline-flex flex-wrap items-center gap-2 px-3 py-1 rounded-full bg-white/10 border border-white/15 text-xs font-semibold text-amber-300">
            <span>PIURA, PERÚ • GOBIERNOS LOCALES</span>
            <span>•</span>
            <span>ANÁLISIS GERENCIAL COMPARADO</span>
          </div>
          <h2 class="font-display font-extrabold text-2xl sm:text-4xl lg:text-[40px] leading-tight tracking-tight">
            Comparativo de Planes de Gobierno Digital (PGD): Municipalidades Distritales de Colán, Tambogrande y Castilla
          </h2>
          <p class="text-slate-200 text-base sm:text-lg leading-relaxed max-w-3xl">
            Análisis comparativo de infraestructura tecnológica (hardware y software), capacidades administrativas, diagnóstico FODA y hoja de ruta de transformación digital.
          </p>
          <div class="pt-2 flex flex-wrap items-center gap-3">
            <button type="button" onclick="goToSlide(1)" class="px-5 py-2.5 rounded-xl bg-teal-500 hover:bg-teal-400 text-navy-900 font-bold text-sm shadow-lg transition flex items-center gap-2">
              Iniciar Exposición por Módulos
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M13 7l5 5m0 0l-5 5m5-5H6"/></svg>
            </button>
            <button type="button" onclick="goToSlide(6)" class="px-5 py-2.5 rounded-xl bg-white/10 hover:bg-white/20 text-white font-semibold text-sm border border-white/20 transition">
              6. Diagrama de Flujo (8 UIT)
            </button>
            <button type="button" onclick="goToSlide(7)" class="px-5 py-2.5 rounded-xl bg-blue-600/80 hover:bg-blue-500 text-white font-semibold text-sm border border-blue-400/30 transition">
              7. Aplicación Web SIGA
            </button>
          </div>
        </div>
      </div>

      <!-- 4 Tarjetas de Indicadores Clave (KPIs) -->
      <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4 sm:gap-5">
        <!-- KPI 1 -->
        <div class="bg-white rounded-2xl p-5 border border-slate-200/90 shadow-sm hover:shadow-md transition">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Alcance Institucional</span>
            <span class="w-9 h-9 rounded-xl bg-navy-900/10 text-navy-900 flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M19 21V5a2 2 0 00-2-2H7a2 2 0 00-2 2v16m14 0h2m-2 0h-5m-9 0H3m2 0h5M9 7h1m-1 4h1m4-4h1m-1 4h1m-5 10v-5a1 1 0 011-1h2a1 1 0 011 1v5m-4 0h4"/></svg>
            </span>
          </div>
          <p class="font-display font-extrabold text-3xl text-navy-900 mt-3">3 Municipalidades</p>
          <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-snug">
            Distritales de la región Piura: <strong>Colán</strong> (Pueblo Nuevo de Colán), <strong>Tambogrande</strong> y <strong>Castilla</strong>.
          </p>
        </div>

        <!-- KPI 2 -->
        <div class="bg-white rounded-2xl p-5 border border-slate-200/90 shadow-sm hover:shadow-md transition">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Parque Informático Total</span>
            <span class="w-9 h-9 rounded-xl bg-blue-50 text-blue-600 flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9.75 17L9 20l-1 1h8l-1-1-.75-3M3 13h18M5 17h14a2 2 0 002-2V5a2 2 0 00-2-2H5a2 2 0 00-2 2v10a2 2 0 002 2z"/></svg>
            </span>
          </div>
          <p class="font-display font-extrabold text-3xl text-navy-900 mt-3">598 Equipos</p>
          <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-snug">
            <span class="text-blue-600 font-semibold">62</span> en Colán, <span class="text-teal-600 font-semibold">244</span> en Tambogrande y <span class="text-indigo-600 font-semibold">292</span> en Castilla (PCs y laptops).
          </p>
        </div>

        <!-- KPI 3 -->
        <div class="bg-white rounded-2xl p-5 border border-slate-200/90 shadow-sm hover:shadow-md transition">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Capacidad de Cómputo Central</span>
            <span class="w-9 h-9 rounded-xl bg-teal-50 text-teal-600 flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 12h14M5 12a2 2 0 01-2-2V6a2 2 0 012-2h14a2 2 0 012 2v4a2 2 0 01-2 2M5 12a2 2 0 00-2 2v4a2 2 0 002 2h14a2 2 0 002-2v-4a2 2 0 00-2-2m-2-4h.01M17 16h.01"/></svg>
            </span>
          </div>
          <p class="font-display font-extrabold text-3xl text-navy-900 mt-3">12 Servidores</p>
          <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-snug">
            <span class="text-blue-600 font-semibold">2</span> en Colán (sin Data Center), <span class="text-teal-600 font-semibold">3</span> en Tambogrande (DC propio) y <span class="text-indigo-600 font-semibold">7</span> en Castilla (2 sedes).
          </p>
        </div>

        <!-- KPI 4 -->
        <div class="bg-white rounded-2xl p-5 border border-slate-200/90 shadow-sm hover:shadow-md transition">
          <div class="flex items-center justify-between">
            <span class="text-xs font-bold uppercase tracking-wider text-slate-500">Ejecución SIAF 2023 (ODT)</span>
            <span class="w-9 h-9 rounded-xl bg-amber-50 text-amber-600 flex items-center justify-center">
              <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 8c-1.657 0-3 .895-3 2s1.343 2 3 2 3 .895 3 2-1.343 2-3 2m0-8c1.11 0 2.08.402 2.599 1M12 8V7m0 1v8m0 0v1m0-1c-1.11 0-2.08-.402-2.599-1M21 12a9 9 0 11-18 0 9 9 0 0118 0z"/></svg>
            </span>
          </div>
          <p class="font-display font-extrabold text-2xl sm:text-3xl text-navy-900 mt-3">S/ 846,882.13</p>
          <p class="text-xs sm:text-sm text-slate-600 mt-1.5 leading-snug">
            <strong>90.02%</strong> del PIM (S/ 940,741) ejecutado en Meta 0057 reportada por <strong>Castilla</strong>.
          </p>
        </div>
      </div>

      <!-- Tarjetas de Perfil Rápido por Municipalidad -->
      <div>
        <div class="flex items-center justify-between mb-3">
          <h3 class="font-display font-bold text-lg sm:text-xl text-navy-900">Perfil Estratégico por Entidad Municipal</h3>
          <span class="text-xs text-slate-500">Haz clic en un módulo inferior de cada tarjeta para profundizar</span>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
          <!-- Perfil Colán -->
          <article data-muni="colan" class="muni-card bg-white rounded-2xl border-2 border-colan-border shadow-sm overflow-hidden flex flex-col justify-between">
            <div>
              <div class="bg-colan text-white px-6 py-4 flex items-center justify-between">
                <div>
                  <span class="text-[11px] uppercase tracking-wider font-semibold text-blue-100">Provincia de Paita • Piura</span>
                  <h4 class="font-display font-bold text-xl">M.D. de Colán</h4>
                  <p class="text-xs text-blue-100">Pueblo Nuevo de Colán</p>
                </div>
                <span class="px-3 py-1 rounded-full bg-white/15 text-xs font-bold">62 Equipos</span>
              </div>
              <div class="p-6 space-y-4">
                <div class="grid grid-cols-2 gap-3 text-center">
                  <div class="bg-colan-light rounded-xl p-3 border border-colan-border/60">
                    <span class="block text-xs text-slate-500 font-medium">Servidores</span>
                    <span class="font-display font-extrabold text-lg text-colan">2 Físicos</span>
                    <span class="block text-[11px] text-slate-500">Sin Data Center</span>
                  </div>
                  <div class="bg-colan-light rounded-xl p-3 border border-colan-border/60">
                    <span class="block text-xs text-slate-500 font-medium">Conectividad</span>
                    <span class="font-display font-extrabold text-lg text-colan">Radio Enlace</span>
                    <span class="block text-[11px] text-slate-500">115 IPs IPv4</span>
                  </div>
                </div>
                <div class="space-y-2 text-sm">
                  <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80">
                    <span class="text-xs font-bold uppercase text-emerald-700 block">Principal Fortaleza</span>
                    <p class="text-slate-700 font-medium mt-0.5">Infraestructura tecnológica básica (UPS, 2 HP ProLiant, licencias ofimática y AutoCAD).</p>
                  </div>
                  <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80">
                    <span class="text-xs font-bold uppercase text-rose-700 block">Principal Debilidad</span>
                    <p class="text-slate-700 font-medium mt-0.5">Ausencia de un Data Center estandarizado y sin presupuesto asignado a Sistemas.</p>
                  </div>
                  <div class="p-3 rounded-xl bg-amber-50/70 border border-amber-200">
                    <span class="text-xs font-bold uppercase text-amber-800 block">Prioridad Estratégica</span>
                    <p class="text-navy-900 font-semibold mt-0.5">Fortalecimiento de la infraestructura y continuidad operativa.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="px-6 py-3 bg-slate-50 border-t border-slate-200/80 flex items-center justify-between text-xs font-semibold">
              <button type="button" onclick="focusAndGo('colan', 1)" class="text-colan hover:underline">Ver Hardware →</button>
              <button type="button" onclick="focusAndGo('colan', 3)" class="text-colan hover:underline">Ver Gestión →</button>
              <button type="button" onclick="focusAndGo('colan', 4)" class="text-colan hover:underline">Ver FODA →</button>
            </div>
          </article>

          <!-- Perfil Tambogrande -->
          <article data-muni="tambogrande" class="muni-card bg-white rounded-2xl border-2 border-tambo-border shadow-sm overflow-hidden flex flex-col justify-between">
            <div>
              <div class="bg-tambo text-white px-6 py-4 flex items-center justify-between">
                <div>
                  <span class="text-[11px] uppercase tracking-wider font-semibold text-teal-100">Provincia de Piura • Piura</span>
                  <h4 class="font-display font-bold text-xl">M.D. de Tambogrande</h4>
                  <p class="text-xs text-teal-100">Interconexión de 11 Sedes</p>
                </div>
                <span class="px-3 py-1 rounded-full bg-white/15 text-xs font-bold">244 Equipos</span>
              </div>
              <div class="p-6 space-y-4">
                <div class="grid grid-cols-2 gap-3 text-center">
                  <div class="bg-tambo-light rounded-xl p-3 border border-tambo-border/60">
                    <span class="block text-xs text-slate-500 font-medium">Servidores</span>
                    <span class="font-display font-extrabold text-lg text-tambo">3 en DC Propio</span>
                    <span class="block text-[11px] text-slate-500">WS 2012/2019/2022</span>
                  </div>
                  <div class="bg-tambo-light rounded-xl p-3 border border-tambo-border/60">
                    <span class="block text-xs text-slate-500 font-medium">Conectividad</span>
                    <span class="font-display font-extrabold text-lg text-tambo">200 Mbps Sim.</span>
                    <span class="block text-[11px] text-slate-500">11 sedes a 100 Mbps</span>
                  </div>
                </div>
                <div class="space-y-2 text-sm">
                  <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80">
                    <span class="text-xs font-bold uppercase text-emerald-700 block">Principal Fortaleza</span>
                    <p class="text-slate-700 font-medium mt-0.5">Data Center propio, conectividad institucional (11 sedes) y desarrollos propios.</p>
                  </div>
                  <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80">
                    <span class="text-xs font-bold uppercase text-rose-700 block">Principal Debilidad</span>
                    <p class="text-slate-700 font-medium mt-0.5">Sistemas operativos antiguos (Windows Server 2012 sin soporte vigente) y brecha Office.</p>
                  </div>
                  <div class="p-3 rounded-xl bg-amber-50/70 border border-amber-200">
                    <span class="text-xs font-bold uppercase text-amber-800 block">Prioridad Estratégica</span>
                    <p class="text-navy-900 font-semibold mt-0.5">Modernización tecnológica y ciberseguridad.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="px-6 py-3 bg-slate-50 border-t border-slate-200/80 flex items-center justify-between text-xs font-semibold">
              <button type="button" onclick="focusAndGo('tambogrande', 1)" class="text-tambo hover:underline">Ver Hardware →</button>
              <button type="button" onclick="focusAndGo('tambogrande', 2)" class="text-tambo hover:underline">Ver Software →</button>
              <button type="button" onclick="focusAndGo('tambogrande', 4)" class="text-tambo hover:underline">Ver FODA →</button>
            </div>
          </article>

          <!-- Perfil Castilla -->
          <article data-muni="castilla" class="muni-card bg-white rounded-2xl border-2 border-castilla-border shadow-sm overflow-hidden flex flex-col justify-between">
            <div>
              <div class="bg-castilla text-white px-6 py-4 flex items-center justify-between">
                <div>
                  <span class="text-[11px] uppercase tracking-wider font-semibold text-indigo-100">Provincia de Piura • Piura</span>
                  <h4 class="font-display font-bold text-xl">M.D. de Castilla</h4>
                  <p class="text-xs text-indigo-100">Mayor Parque Informático</p>
                </div>
                <span class="px-3 py-1 rounded-full bg-white/15 text-xs font-bold">292 Equipos</span>
              </div>
              <div class="p-6 space-y-4">
                <div class="grid grid-cols-2 gap-3 text-center">
                  <div class="bg-castilla-light rounded-xl p-3 border border-castilla-border/60">
                    <span class="block text-xs text-slate-500 font-medium">Servidores</span>
                    <span class="font-display font-extrabold text-lg text-castilla">7 Operativos</span>
                    <span class="block text-[11px] text-slate-500">Biblioteca y GAT Rentas</span>
                  </div>
                  <div class="bg-castilla-light rounded-xl p-3 border border-castilla-border/60">
                    <span class="block text-xs text-slate-500 font-medium">Sistemas MEF</span>
                    <span class="font-display font-extrabold text-lg text-castilla">SIGA y SIAF</span>
                    <span class="block text-[11px] text-slate-500">90.02% Ejecución PIM</span>
                  </div>
                </div>
                <div class="space-y-2 text-sm">
                  <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80">
                    <span class="text-xs font-bold uppercase text-emerald-700 block">Principal Fortaleza</span>
                    <p class="text-slate-700 font-medium mt-0.5">Mayor disponibilidad de equipos (292) y servidores (7), más sistemas SIGA MEF y SIAF-SP.</p>
                  </div>
                  <div class="p-3 rounded-xl bg-slate-50 border border-slate-200/80">
                    <span class="text-xs font-bold uppercase text-rose-700 block">Principal Debilidad</span>
                    <p class="text-slate-700 font-medium mt-0.5">Necesidad de optimizar conectividad (60 Mbps sede principal) y capacidad del Data Center.</p>
                  </div>
                  <div class="p-3 rounded-xl bg-amber-50/70 border border-amber-200">
                    <span class="text-xs font-bold uppercase text-amber-800 block">Prioridad Estratégica</span>
                    <p class="text-navy-900 font-semibold mt-0.5">Integración, escalabilidad y seguridad tecnológica.</p>
                  </div>
                </div>
              </div>
            </div>
            <div class="px-6 py-3 bg-slate-50 border-t border-slate-200/80 flex items-center justify-between text-xs font-semibold">
              <button type="button" onclick="focusAndGo('castilla', 1)" class="text-castilla hover:underline">Ver Hardware →</button>
              <button type="button" onclick="focusAndGo('castilla', 2)" class="text-castilla hover:underline">Ver Software →</button>
              <button type="button" onclick="focusAndGo('castilla', 4)" class="text-castilla hover:underline">Ver FODA →</button>
            </div>
          </article>
        </div>
      </div>
    </section>

    <!-- ============================================================================
         MÓDULO 1: COMPARACIÓN DE HARDWARE (EQUIPAMIENTO E INFRAESTRUCTURA FÍSICA)
         ============================================================================ -->
    <section id="slide-1" class="slide-panel hidden space-y-6">
      <!-- Encabezado de Sección -->
      <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm flex flex-col md:flex-row md:items-center md:justify-between gap-4">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-teal-600">Módulo 01 • Dimensión Física</span>
          <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-navy-900 mt-1">
            Comparación de Hardware (Equipamiento e Infraestructura Física)
          </h2>
          <p class="text-slate-600 text-sm sm:text-base mt-1">
            Análisis cuantitativo y cualitativo del parque informático, servidores, centros de datos, redes de comunicación y periféricos.
          </p>
        </div>
        <div class="flex items-center gap-2 shrink-0">
          <button type="button" id="hwViewCardsBtn" onclick="setHwView('cards')"
            class="px-3.5 py-2 rounded-xl text-xs font-bold bg-navy-900 text-white shadow-sm transition">
            Vista Tarjetas Detalladas
          </button>
          <button type="button" id="hwViewTableBtn" onclick="setHwView('table')"
            class="px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            Vista Matriz Comparativa
          </button>
        </div>
      </div>

      <!-- Visualizaciones Gráficas Interactivas (Chart.js) -->
      <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
        <!-- Gráfico 1: Parque Informático -->
        <div class="bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm">
          <div class="flex items-start justify-between mb-4">
            <div>
              <h3 class="font-display font-bold text-base sm:text-lg text-navy-900">Parque Informático: PCs de Escritorio vs. Laptops</h3>
              <p class="text-xs text-slate-500">Total acumulado: 598 equipos (62 Colán • 244 Tambogrande • 292 Castilla)</p>
            </div>
            <span class="px-2.5 py-1 rounded-lg bg-blue-50 text-blue-700 text-xs font-bold">Unidades</span>
          </div>
          <div class="relative h-64 sm:h-72 w-full">
            <canvas id="chartComputers"></canvas>
          </div>
        </div>

        <!-- Gráfico 2: Servidores e Impresoras -->
        <div class="bg-white rounded-2xl p-5 sm:p-6 border border-slate-200 shadow-sm">
          <div class="flex items-start justify-between mb-4">
            <div>
              <h3 class="font-display font-bold text-base sm:text-lg text-navy-900">Servidores Físicos e Impresoras Institucionales</h3>
              <p class="text-xs text-slate-500">Capacidad de procesamiento central vs. equipamiento de impresión</p>
            </div>
            <span class="px-2.5 py-1 rounded-lg bg-teal-50 text-teal-700 text-xs font-bold">Escala Dual</span>
          </div>
          <div class="relative h-64 sm:h-72 w-full">
            <canvas id="chartServersPrinters"></canvas>
          </div>
        </div>
      </div>

      <!-- VISTA A: Tarjetas Expandibles por Categoría de Hardware -->
      <div id="hwCardsContainer" class="space-y-5">
        <!-- Categoría 1: Computadoras y Laptops -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
            <div class="flex items-center gap-3">
              <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">1</span>
              <h3 class="font-display font-bold text-lg text-navy-900">Computadoras y Laptops</h3>
            </div>
            <span class="text-xs font-semibold text-slate-500">Desglose por arquitectura y sedes</span>
          </div>
          <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
            <!-- Colán -->
            <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-colan text-base">M.D. de Colán</span>
                <span class="px-2.5 py-0.5 rounded-full bg-colan text-white text-xs font-bold">62 equipos</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-colan mt-2 shrink-0"></span>
                  <span><strong>48 PCs de escritorio:</strong> 20 Core i3, 22 Core i5, 6 Core i7.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-colan mt-2 shrink-0"></span>
                  <span><strong>14 Laptops/portátiles:</strong> 10 Core i5, 4 Core i7.</span>
                </li>
              </ul>
            </div>
            <!-- Tambogrande -->
            <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-tambo text-base">M.D. de Tambogrande</span>
                <span class="px-2.5 py-0.5 rounded-full bg-tambo text-white text-xs font-bold">244 equipos</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-tambo mt-2 shrink-0"></span>
                  <span><strong>220 PCs de escritorio:</strong> 141 Core i5, 50 Core i7, 20 Core i3, etc.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-tambo mt-2 shrink-0"></span>
                  <span><strong>24 Laptops/portátiles:</strong> 17 Core i5, 5 Core i7, 2 Core i3.</span>
                </li>
              </ul>
            </div>
            <!-- Castilla -->
            <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-castilla text-base">M.D. de Castilla</span>
                <span class="px-2.5 py-0.5 rounded-full bg-castilla text-white text-xs font-bold">292 equipos</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-castilla mt-2 shrink-0"></span>
                  <span><strong>268 PCs de escritorio:</strong> 120 Sede Principal, 40 Mercado N°2, 32 GAT Rentas, 32 Biblioteca Virtual, etc.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-castilla mt-2 shrink-0"></span>
                  <span><strong>24 Laptops/portátiles.</strong></span>
                </li>
              </ul>
            </div>
          </div>
        </div>

        <!-- Categoría 2: Servidores y Data Center -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
            <div class="flex items-center gap-3">
              <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">2</span>
              <h3 class="font-display font-bold text-lg text-navy-900">Servidores y Data Center</h3>
            </div>
            <span class="text-xs font-semibold text-slate-500">Almacenamiento, procesamiento y respaldo</span>
          </div>
          <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
            <!-- Colán -->
            <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-colan text-base">M.D. de Colán</span>
                <span class="px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-800 text-xs font-bold">2 servidores</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-colan mt-2 shrink-0"></span>
                  <span><strong>2 servidores físicos:</strong> HP ProLiant DL360 Gen10 plus y HP ProLiant DL380 Gen9.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-rose-500 mt-2 shrink-0"></span>
                  <span><strong>Sin Data Center estandarizado:</strong> solo gabinete acondicionado de 42 RU Satra con UPS Forza CX22200 y Smart UPS RC3000.</span>
                </li>
              </ul>
            </div>
            <!-- Tambogrande -->
            <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-tambo text-base">M.D. de Tambogrande</span>
                <span class="px-2.5 py-0.5 rounded-full bg-tambo text-white text-xs font-bold">3 servidores (DC Propio)</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-amber-500 mt-2 shrink-0"></span>
                  <span><strong>Servidor Windows Server 2012 Standard:</strong> 24 GB RAM, 3 TB disco.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-tambo mt-2 shrink-0"></span>
                  <span><strong>Servidor Windows Server 2019 Standard:</strong> 32 GB RAM, 4 TB disco.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-tambo mt-2 shrink-0"></span>
                  <span><strong>Servidor Windows Server 2022 Standard:</strong> 2 TB RAM, 4 TB disco, con SQL Server.</span>
                </li>
              </ul>
            </div>
            <!-- Castilla -->
            <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-castilla text-base">M.D. de Castilla</span>
                <span class="px-2.5 py-0.5 rounded-full bg-castilla text-white text-xs font-bold">7 servidores</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-castilla mt-2 shrink-0"></span>
                  <span><strong>3 servidores</strong> en Sede Biblioteca Virtual.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-castilla mt-2 shrink-0"></span>
                  <span><strong>4 servidores</strong> en Sede GAT Rentas.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-indigo-500 mt-2 shrink-0"></span>
                  <span><strong>Proyecto (P.08):</strong> ampliar capacidad de procesamiento, almacenamiento y respaldo del Data Center.</span>
                </li>
              </ul>
            </div>
          </div>
        </div>

        <!-- Categoría 3: Redes, Conectividad y Comunicaciones -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
            <div class="flex items-center gap-3">
              <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">3</span>
              <h3 class="font-display font-bold text-lg text-navy-900">Redes, Conectividad y Comunicaciones</h3>
            </div>
            <span class="text-xs font-semibold text-slate-500">Topología, ancho de banda y equipamiento activo</span>
          </div>
          <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
            <!-- Colán -->
            <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-colan text-base">M.D. de Colán</span>
                <span class="px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-800 text-xs font-bold">Radio Enlace</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-colan mt-2 shrink-0"></span>
                  <span>Conexión de internet provista mediante <strong>radio enlace</strong>.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-colan mt-2 shrink-0"></span>
                  <span>Disponen de <strong>115 direcciones IPv4</strong>.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-colan mt-2 shrink-0"></span>
                  <span>Switch <strong>MikroTik Cloud Core Router CR1009</strong> en gabinete principal.</span>
                </li>
              </ul>
            </div>
            <!-- Tambogrande -->
            <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-tambo text-base">M.D. de Tambogrande</span>
                <span class="px-2.5 py-0.5 rounded-full bg-teal-100 text-teal-800 text-xs font-bold">200 Mbps Simétrico</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-tambo mt-2 shrink-0"></span>
                  <span><strong>30 switches</strong> (24 Ubiquiti, 3 MikroTik, 3 Aruba) y <strong>5 Access Points</strong>.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-tambo mt-2 shrink-0"></span>
                  <span>Enlace de internet simétrico de <strong>200 Mbps (Claro)</strong> e interconexión punto a punto con <strong>11 sedes (100 Mbps)</strong>.</span>
                </li>
              </ul>
            </div>
            <!-- Castilla -->
            <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-castilla text-base">M.D. de Castilla</span>
                <span class="px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800 text-xs font-bold">27 Access Points</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-castilla mt-2 shrink-0"></span>
                  <span><strong>31 switches</strong> (21 TP-Link, 4 D-Link, 6 SATRA), <strong>9 routers</strong> y <strong>27 Access Points</strong> inalámbricos.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-castilla mt-2 shrink-0"></span>
                  <span>Ancho de banda de <strong>60 Mbps en Sede Principal</strong> y hasta <strong>200 Mbps en sedes externas</strong>.</span>
                </li>
              </ul>
            </div>
          </div>
        </div>

        <!-- Categoría 4: Impresoras, Cámaras y Periféricos -->
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
          <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
            <div class="flex items-center gap-3">
              <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">4</span>
              <h3 class="font-display font-bold text-lg text-navy-900">Impresoras, Cámaras y Periféricos</h3>
            </div>
            <span class="text-xs font-semibold text-slate-500">Digitalización, videovigilancia y audio/comunicación</span>
          </div>
          <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
            <!-- Colán -->
            <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-colan text-base">M.D. de Colán</span>
                <span class="px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-800 text-xs font-bold">46 Impresoras</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-colan mt-2 shrink-0"></span>
                  <span><strong>46 impresoras:</strong> 20 multifuncionales de inyección a tinta, 25 multifuncionales láser y 1 plotter.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-colan mt-2 shrink-0"></span>
                  <span><strong>4 fotocopiadoras.</strong></span>
                </li>
              </ul>
            </div>
            <!-- Tambogrande -->
            <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-tambo text-base">M.D. de Tambogrande</span>
                <span class="px-2.5 py-0.5 rounded-full bg-teal-100 text-teal-800 text-xs font-bold">112 Impresoras</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-tambo mt-2 shrink-0"></span>
                  <span><strong>112 impresoras</strong> (72 Brother, 27 básicas, 9 Ricoh, 4 Plotters) y <strong>4 escáneres</strong>.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-tambo mt-2 shrink-0"></span>
                  <span><strong>21 cámaras de videovigilancia</strong> (16 Dahua PTZ, 5 Hikvision PTZ Domo) y proyecto de renovación (P09).</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-tambo mt-2 shrink-0"></span>
                  <span><strong>2 lectores biométricos ZKTECO.</strong></span>
                </li>
              </ul>
            </div>
            <!-- Castilla -->
            <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-3">
              <div class="flex items-center justify-between">
                <span class="font-display font-bold text-castilla text-base">M.D. de Castilla</span>
                <span class="px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800 text-xs font-bold">88 Impresoras</span>
              </div>
              <ul class="text-sm text-slate-700 space-y-2">
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-castilla mt-2 shrink-0"></span>
                  <span><strong>88 impresoras</strong> y <strong>6 proyectores multimedia</strong>.</span>
                </li>
                <li class="flex items-start gap-2">
                  <span class="w-1.5 h-1.5 rounded-full bg-castilla mt-2 shrink-0"></span>
                  <span><strong>Equipos de comunicación:</strong> amplificadores de audio/video, 10 micrófonos, parlantes, UPS y teléfonos IP.</span>
                </li>
              </ul>
            </div>
          </div>
        </div>
      </div>

      <!-- VISTA B: Matriz Tabular Completa de Hardware -->
      <div id="hwTableContainer" class="hidden bg-white rounded-2xl border border-slate-200 shadow-sm overflow-x-auto">
        <table class="w-full text-left border-collapse min-w-[850px]">
          <thead>
            <tr class="bg-navy-900 text-white text-xs uppercase tracking-wider">
              <th class="p-4 w-48 font-bold">Categoría Hardware</th>
              <th data-muni="colan" class="muni-col p-4 bg-colan font-bold">M.D. de Colán</th>
              <th data-muni="tambogrande" class="muni-col p-4 bg-tambo font-bold">M.D. de Tambogrande</th>
              <th data-muni="castilla" class="muni-col p-4 bg-castilla font-bold">M.D. de Castilla</th>
            </tr>
          </thead>
          <tbody class="divide-y divide-slate-200 text-sm text-slate-700">
            <tr>
              <td class="p-4 font-bold text-navy-900 bg-slate-50">Computadoras y Laptops</td>
              <td data-muni="colan" class="muni-col p-4 align-top">
                <strong>62 equipos en total:</strong><br/>
                • 48 PCs de escritorio (20 Core i3, 22 Core i5, 6 Core i7)<br/>
                • 14 Laptops/portátiles (10 Core i5, 4 Core i7)
              </td>
              <td data-muni="tambogrande" class="muni-col p-4 align-top">
                <strong>244 equipos en total:</strong><br/>
                • 220 PCs de escritorio (141 Core i5, 50 Core i7, 20 Core i3, etc.)<br/>
                • 24 Laptops/portátiles (17 Core i5, 5 Core i7, 2 Core i3)
              </td>
              <td data-muni="castilla" class="muni-col p-4 align-top">
                <strong>292 equipos en total:</strong><br/>
                • 268 PCs de escritorio (120 Sede Principal, 40 Mercado N°2, 32 GAT Rentas, 32 Biblioteca Virtual, etc.)<br/>
                • 24 Laptops/portátiles
              </td>
            </tr>
            <tr>
              <td class="p-4 font-bold text-navy-900 bg-slate-50">Servidores y Data Center</td>
              <td data-muni="colan" class="muni-col p-4 align-top">
                <strong>2 servidores físicos:</strong> HP ProLiant DL360 Gen10 plus y HP ProLiant DL380 Gen9.<br/>
                No disponen de Data Center estandarizado, solo gabinete acondicionado de 42 RU Satra con UPS Forza CX22200 y Smart UPS RC3000.
              </td>
              <td data-muni="tambogrande" class="muni-col p-4 align-top">
                <strong>3 servidores en Data Center propio:</strong><br/>
                • Windows Server 2012 Standard (24 GB RAM, 3 TB disco)<br/>
                • Windows Server 2019 Standard (32 GB RAM, 4 TB disco)<br/>
                • Windows Server 2022 Standard (2 TB RAM, 4 TB disco, con SQL Server)
              </td>
              <td data-muni="castilla" class="muni-col p-4 align-top">
                <strong>7 servidores en operación:</strong><br/>
                • 3 servidores en Sede Biblioteca Virtual<br/>
                • 4 servidores en Sede GAT Rentas<br/>
                Proyecto (P.08) para ampliar capacidad de procesamiento, almacenamiento y respaldo del Data Center.
              </td>
            </tr>
            <tr>
              <td class="p-4 font-bold text-navy-900 bg-slate-50">Redes, Conectividad y Comunicaciones</td>
              <td data-muni="colan" class="muni-col p-4 align-top">
                Conexión de internet provista mediante radio enlace. Disponen de 115 direcciones IPv4. Switch MikroTik Cloud Core Router CR1009 en gabinete principal.
              </td>
              <td data-muni="tambogrande" class="muni-col p-4 align-top">
                30 switches (24 Ubiquiti, 3 MikroTik, 3 Aruba) y 5 Access Points. Enlace de internet simétrico de 200 Mbps (Claro) e interconexión punto a punto con 11 sedes (100 Mbps).
              </td>
              <td data-muni="castilla" class="muni-col p-4 align-top">
                31 switches (21 TP-Link, 4 D-Link, 6 SATRA), 9 routers y 27 Access Points inalámbricos. Ancho de banda de 60 Mbps en Sede Principal y hasta 200 Mbps en sedes externas.
              </td>
            </tr>
            <tr>
              <td class="p-4 font-bold text-navy-900 bg-slate-50">Impresoras, Cámaras y Periféricos</td>
              <td data-muni="colan" class="muni-col p-4 align-top">
                46 impresoras (20 multifuncionales de inyección a tinta, 25 multifuncionales láser y 1 plotter). 4 fotocopiadoras.
              </td>
              <td data-muni="tambogrande" class="muni-col p-4 align-top">
                112 impresoras (72 Brother, 27 básicas, 9 Ricoh, 4 Plotters) y 4 escáneres. 21 cámaras de videovigilancia (16 Dahua PTZ, 5 Hikvision PTZ Domo) y proyecto de renovación (P09). 2 lectores biométricos ZKTECO.
              </td>
              <td data-muni="castilla" class="muni-col p-4 align-top">
                88 impresoras y 6 proyectores multimedia. Equipos de comunicación: amplificadores de audio/video, 10 micrófonos, parlantes, UPS y teléfonos IP.
              </td>
            </tr>
          </tbody>
        </table>
      </div>
    </section>

    <!-- ============================================================================
         MÓDULO 2: COMPARACIÓN DE SOFTWARE (BASE, APLICACIÓN Y DESARROLLO)
         ============================================================================ -->
    <section id="slide-2" class="slide-panel hidden space-y-6">
      <!-- Encabezado + Sub-navegación por Capas de Software -->
      <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm space-y-4">
        <div class="flex flex-col md:flex-row md:items-center md:justify-between gap-4">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider text-indigo-600">Módulo 02 • Dimensión Lógica y Aplicativa</span>
            <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-navy-900 mt-1">
              Comparación de Software (Base, Aplicación y Desarrollo)
            </h2>
            <p class="text-slate-600 text-sm sm:text-base mt-1">
              Licenciamiento de sistemas operativos, aplicativos administrativos/MEF, plataformas ciudadanas y entornos de programación.
            </p>
          </div>
        </div>

        <!-- Pestañas internas de Software -->
        <div class="flex flex-wrap gap-2 pt-2 border-t border-slate-100">
          <button type="button" data-sw-tab="all" onclick="filterSoftwareLayer('all')"
            class="sw-tab px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-navy-900 text-white shadow-sm transition">
            Todas las Capas (3)
          </button>
          <button type="button" data-sw-tab="base" onclick="filterSoftwareLayer('base')"
            class="sw-tab px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            1. Software Base (SO)
          </button>
          <button type="button" data-sw-tab="app" onclick="filterSoftwareLayer('app')"
            class="sw-tab px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            2. Aplicación y Gestión Municipal
          </button>
          <button type="button" data-sw-tab="dev" onclick="filterSoftwareLayer('dev')"
            class="sw-tab px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            3. Programación, Entornos y BD
          </button>
        </div>
      </div>

      <!-- CAPA 1: Software Base (Sistemas Operativos) -->
      <div data-sw-layer="base" class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">1</span>
            <h3 class="font-display font-bold text-lg text-navy-900">Software Base (Sistemas Operativos)</h3>
          </div>
          <span class="text-xs font-semibold text-slate-500">Licenciamiento en terminales y servidores</span>
        </div>

        <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- Colán -->
          <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-colan text-base">M.D. de Colán</span>
              <span class="px-2.5 py-0.5 rounded-full bg-colan text-white text-xs font-bold">62 licencias</span>
            </div>
            <p class="text-sm text-slate-700 leading-relaxed">
              <strong>62 licencias de Sistema Operativo</strong> registradas (entornos compatibles Windows/Linux) para terminales y servidores.
            </p>
            <div class="p-2.5 rounded-lg bg-white border border-colan-border/70 text-xs text-slate-600">
              Cobertura 1:1 respecto a sus 62 equipos de cómputo declarados.
            </div>
          </div>

          <!-- Tambogrande -->
          <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-tambo text-base">M.D. de Tambogrande</span>
              <span class="px-2.5 py-0.5 rounded-full bg-tambo text-white text-xs font-bold">9 licencias Server</span>
            </div>
            <div class="text-sm text-slate-700 space-y-1.5">
              <p class="font-semibold text-navy-900">Servidores corporativos:</p>
              <ul class="space-y-1">
                <li class="flex items-center justify-between bg-white px-3 py-1.5 rounded-lg border border-amber-300">
                  <span class="font-medium text-amber-900">Windows Server 2012</span>
                  <span class="text-xs font-bold text-amber-700">3 licencias</span>
                </li>
                <li class="flex items-center justify-between bg-white px-3 py-1.5 rounded-lg border border-slate-200">
                  <span>Windows Server 2019</span>
                  <span class="text-xs font-bold text-tambo">3 licencias</span>
                </li>
                <li class="flex items-center justify-between bg-white px-3 py-1.5 rounded-lg border border-slate-200">
                  <span>Windows Server 2022</span>
                  <span class="text-xs font-bold text-tambo">3 licencias</span>
                </li>
              </ul>
            </div>
            <!-- Alerta visual -->
            <div class="p-3 rounded-xl bg-amber-50 border border-amber-300 flex items-start gap-2.5 text-xs text-amber-900">
              <svg class="w-4 h-4 text-amber-600 shrink-0 mt-0.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01m-6.938 4h13.856c1.54 0 2.502-1.667 1.732-3L13.732 4c-.77-1.333-2.694-1.333-3.464 0L3.34 16c-.77 1.333.192 3 1.732 3z"/></svg>
              <span><strong>Alerta Crítica:</strong> Uso de Windows Server 2012 (sin soporte vigente) y brecha de licenciamiento en estaciones de trabajo frente a su parque de 244 equipos.</span>
            </div>
          </div>

          <!-- Castilla -->
          <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-castilla text-base">M.D. de Castilla</span>
              <span class="px-2.5 py-0.5 rounded-full bg-castilla text-white text-xs font-bold">124 licencias SO</span>
            </div>
            <div class="text-sm text-slate-700 space-y-1.5">
              <p class="font-semibold text-navy-900">Estaciones de trabajo:</p>
              <ul class="space-y-1">
                <li class="flex items-center justify-between bg-white px-3 py-1.5 rounded-lg border border-slate-200">
                  <span>Windows 10 Pro</span>
                  <span class="text-xs font-bold text-castilla">59 licencias</span>
                </li>
                <li class="flex items-center justify-between bg-white px-3 py-1.5 rounded-lg border border-slate-200">
                  <span>Windows 11 Pro</span>
                  <span class="text-xs font-bold text-castilla">65 licencias</span>
                </li>
              </ul>
            </div>
            <div class="p-3 rounded-xl bg-indigo-50 border border-indigo-200 text-xs text-indigo-950">
              <strong>Proyecto (P.04):</strong> Implementación y configuración de <strong>IPv6</strong>. (Nota: equipos con Windows 10 Pro requieren verificar vigencia de soporte).
            </div>
          </div>
        </div>
      </div>

      <!-- CAPA 2: Software de Aplicación y Gestión Municipal -->
      <div data-sw-layer="app" class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">2</span>
            <h3 class="font-display font-bold text-lg text-navy-900">Software de Aplicación y Gestión Municipal</h3>
          </div>
          <span class="text-xs font-semibold text-slate-500">Ofimática, seguridad, sistemas MEF y servicios ciudadanos</span>
        </div>

        <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- Colán -->
          <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-colan text-base">M.D. de Colán</span>
              <span class="px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-800 text-xs font-bold">Core Básico</span>
            </div>
            <ul class="text-sm text-slate-700 space-y-2.5">
              <li class="bg-white p-2.5 rounded-lg border border-slate-200">
                <strong class="text-navy-900">Ofimática:</strong> 62 licencias (Word, Excel, PowerPoint).
              </li>
              <li class="bg-white p-2.5 rounded-lg border border-slate-200">
                <strong class="text-navy-900">Diseño/CAD:</strong> AutoCAD (3 licencias).
              </li>
              <li class="bg-white p-2.5 rounded-lg border border-slate-200">
                <strong class="text-navy-900">Seguridad:</strong> 90 licencias de Antivirus Corporativo.
              </li>
              <li class="bg-white p-2.5 rounded-lg border border-slate-200">
                <strong class="text-navy-900">Plataformas:</strong> Portal de Transparencia Estándar (PTE), Mesa de Partes Virtual (Facilita Perú) y Gob.pe.
              </li>
            </ul>
          </div>

          <!-- Tambogrande -->
          <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-tambo text-base">M.D. de Tambogrande</span>
              <span class="px-2.5 py-0.5 rounded-full bg-teal-100 text-teal-800 text-xs font-bold">500 Lic. Antivirus</span>
            </div>
            <ul class="text-sm text-slate-700 space-y-2.5">
              <li class="bg-white p-2.5 rounded-lg border border-amber-200">
                <strong class="text-navy-900">Ofimática:</strong> Microsoft Office 2019 (<span class="text-amber-700 font-bold">20 licencias</span> para 244 equipos).
              </li>
              <li class="bg-white p-2.5 rounded-lg border border-slate-200">
                <strong class="text-navy-900">Antivirus:</strong> ESET NOD32 (<span class="text-tambo font-bold">500 licencias</span>).
              </li>
              <li class="bg-white p-2.5 rounded-lg border border-slate-200">
                <strong class="text-navy-900">Sistemas y Servicios:</strong> Clarissa, Melissa, Certificado Digital SSL, SUNARP (Publicidad Registral e Inscripción de Títulos).
              </li>
              <li class="bg-white p-2.5 rounded-lg border border-slate-200">
                <strong class="text-navy-900">Plataformas Públicas:</strong> Gob.pe, Facilita Perú, Libro de Reclamaciones, Denuncias Ciudadanas y PIDE.
              </li>
            </ul>
          </div>

          <!-- Castilla -->
          <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-castilla text-base">M.D. de Castilla</span>
              <span class="px-2.5 py-0.5 rounded-full bg-castilla text-white text-xs font-bold">232 Licencias App</span>
            </div>
            <div class="space-y-2.5 text-sm">
              <div class="bg-white p-3 rounded-lg border border-slate-200">
                <strong class="text-navy-900 block mb-1.5">Sistemas MEF y Administrativos:</strong>
                <div class="flex flex-wrap gap-1.5">
                  <span class="px-2.5 py-1 rounded-md bg-indigo-50 border border-indigo-200 text-xs font-semibold text-castilla">SIGA MEF v23.01.00 (50)</span>
                  <span class="px-2.5 py-1 rounded-md bg-indigo-50 border border-indigo-200 text-xs font-semibold text-castilla">SIAF-SP v23.02.01 (30)</span>
                </div>
              </div>
              <div class="bg-white p-3 rounded-lg border border-slate-200">
                <strong class="text-navy-900 block mb-2">Gestión Financiera / Documental y Social:</strong>
                <div class="flex flex-wrap gap-1.5 text-xs">
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">Trámite Doc. V.1 <strong class="text-castilla">(50)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">SGTM <strong class="text-castilla">(32)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">Clarissa V3 <strong class="text-castilla">(20)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">Melissa V3 <strong class="text-castilla">(20)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">SISFOH APP <strong class="text-castilla">(15)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">Planilla V3 <strong class="text-castilla">(7)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">Inventario V.1 <strong class="text-castilla">(2)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">Registro Civil <strong class="text-castilla">(1)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">RUB PVL <strong class="text-castilla">(1)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">SIEE <strong class="text-castilla">(1)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">SIAC <strong class="text-castilla">(1)</strong></span>
                  <span class="px-2 py-1 rounded bg-slate-100 text-slate-800 font-medium">KARDEX <strong class="text-castilla">(1)</strong></span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>

      <!-- CAPA 3: Software de Programación, Entornos y Bases de Datos -->
      <div data-sw-layer="dev" class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">3</span>
            <h3 class="font-display font-bold text-lg text-navy-900">Software de Programación, Entornos y Bases de Datos</h3>
          </div>
          <span class="text-xs font-semibold text-slate-500">Desarrollo propio, motores BD e innovación proyectada</span>
        </div>

        <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- Colán -->
          <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-colan text-base">M.D. de Colán</span>
              <span class="px-2.5 py-0.5 rounded-full bg-blue-100 text-blue-800 text-xs font-bold">Renovación en Cartera</span>
            </div>
            <ul class="text-sm text-slate-700 space-y-2.5">
              <li class="bg-white p-3 rounded-lg border border-slate-200">
                <strong class="text-navy-900">Gestor de Base de Datos:</strong> SQL Server (1 licencia).
              </li>
              <li class="bg-white p-3 rounded-lg border border-slate-200">
                <strong class="text-navy-900">Planes de renovación:</strong> Cartera incluye proyectos para adquisición de licencias de software (Windows, Office, SQL Server, antivirus).
              </li>
            </ul>
          </div>

          <!-- Tambogrande -->
          <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-tambo text-base">M.D. de Tambogrande</span>
              <span class="px-2.5 py-0.5 rounded-full bg-tambo text-white text-xs font-bold">4 Desarrollos Propios</span>
            </div>
            <div class="text-xs sm:text-sm text-slate-700 space-y-2">
              <p><strong>Lenguajes y Entornos:</strong> Visual Studio Community 2022, Drupal 8, Node JS, C#, VB6, VB.NET, ASP.NET C#.</p>
              <p><strong>Frameworks:</strong> .NET Framework 4.6, NET 7, NET 8.</p>
              <p><strong>Bases de Datos:</strong> SQL Server 2022, MySQL, MariaDB.</p>
              <div class="pt-1">
                <strong class="text-navy-900 block mb-1.5 text-xs uppercase tracking-wide">Desarrollos Propios Destacados:</strong>
                <div class="grid grid-cols-1 gap-1.5 text-xs">
                  <div class="bg-white p-2 rounded-lg border border-tambo-border">
                    <span class="font-bold text-tambo">1. Sistema de Gestión Documentario:</span> Web, SQL Server, VB6 + VB.NET
                  </div>
                  <div class="bg-white p-2 rounded-lg border border-tambo-border">
                    <span class="font-bold text-tambo">2. Sistema de Planilla V3:</span> Escritorio, SQL Server, ASP.NET C#
                  </div>
                  <div class="bg-white p-2 rounded-lg border border-tambo-border">
                    <span class="font-bold text-tambo">3. Mesa de Partes Virtual:</span> Web, SQL Server, ASP.NET C#
                  </div>
                  <div class="bg-white p-2 rounded-lg border border-tambo-border">
                    <span class="font-bold text-tambo">4. Registro Civil:</span> Escritorio, MariaDB, Drupal
                  </div>
                </div>
              </div>
            </div>
          </div>

          <!-- Castilla -->
          <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-castilla text-base">M.D. de Castilla</span>
              <span class="px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800 text-xs font-bold">Proyectos IA & Datos</span>
            </div>
            <div class="space-y-2 text-xs sm:text-sm text-slate-700">
              <div class="bg-white p-3 rounded-lg border border-castilla-border">
                <span class="inline-block px-2 py-0.5 rounded bg-castilla text-white text-[11px] font-bold mb-1">Proyecto P.01</span>
                <p><strong>Desarrollo de Aplicaciones:</strong> Automatización de trámites y servicios del TUPA.</p>
              </div>
              <div class="bg-white p-3 rounded-lg border border-castilla-border">
                <span class="inline-block px-2 py-0.5 rounded bg-castilla text-white text-[11px] font-bold mb-1">Proyecto P.02</span>
                <p><strong>Innovación e Inteligencia Artificial:</strong> Desarrollo de herramientas basadas en IA para atención automática al ciudadano.</p>
              </div>
              <div class="bg-white p-3 rounded-lg border border-castilla-border">
                <span class="inline-block px-2 py-0.5 rounded bg-castilla text-white text-[11px] font-bold mb-1">Proyecto P.09</span>
                <p><strong>Datos Abiertos:</strong> Elaborar y publicar DataSets en la plataforma de datos abiertos.</p>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============================================================================
         MÓDULO 3: COMPARACIÓN A NIVEL ADMINISTRATIVO
         ============================================================================ -->
    <section id="slide-3" class="slide-panel hidden space-y-6">
      <!-- Encabezado -->
      <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm">
        <span class="text-xs font-bold uppercase tracking-wider text-amber-600">Módulo 03 • Dimensión Organizacional y Gerencial</span>
        <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-navy-900 mt-1">
          Comparación a Nivel Administrativo y Gestión Pública
        </h2>
        <p class="text-slate-600 text-sm sm:text-base mt-1">
          Madurez en trámite documentario, talento humano y cultura digital, y gestión logística/presupuestal.
        </p>
      </div>

      <!-- Bloque 1: Trámite documentario y atención al ciudadano -->
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">1</span>
            <h3 class="font-display font-bold text-lg text-navy-900">Trámite Documentario y Atención al Ciudadano</h3>
          </div>
          <span class="text-xs font-semibold text-slate-500">Despliegue del Modelo de Gestión Documental (MGD) y firma digital</span>
        </div>
        <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- Colán -->
          <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-colan text-base">M.D. de Colán</span>
              <span class="px-2.5 py-0.5 rounded-full bg-rose-100 text-rose-800 text-xs font-bold">MGD por iniciar</span>
            </div>
            <p class="text-sm text-slate-700 leading-relaxed">
              Cuenta con <strong>Mesa de Partes Virtual en Facilita Perú</strong>, Portal de Transparencia Estándar y portal en <strong>Gob.pe</strong>.
            </p>
            <div class="p-3 rounded-lg bg-white border border-rose-200 text-xs text-slate-700">
              <strong>Brecha crítica:</strong> No cuenta con Manual de Gestión de Procesos ni catálogo de servicios digitales; el despliegue del Modelo de Gestión Documental (MGD) está por iniciar y persiste cultura orientada al papel.
            </div>
          </div>

          <!-- Tambogrande -->
          <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-tambo text-base">M.D. de Tambogrande</span>
              <span class="px-2.5 py-0.5 rounded-full bg-amber-100 text-amber-800 text-xs font-bold">MGD en proceso</span>
            </div>
            <p class="text-sm text-slate-700 leading-relaxed">
              Cuenta con <strong>Mesa de Partes Digital (desde 2023)</strong>, buzón electrónico, libro de reclamaciones, denuncias ciudadanas, acceso a información pública y seguimiento de trámite en Gob.pe, además del sistema <strong>SIAP</strong>.
            </p>
            <div class="p-3 rounded-lg bg-white border border-amber-200 text-xs text-slate-700">
              <strong>Estado actual:</strong> No cuenta con procesos digitalizados y el MGD está en proceso.
            </div>
          </div>

          <!-- Castilla -->
          <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-3">
            <div class="flex items-center justify-between">
              <span class="font-display font-bold text-castilla text-base">M.D. de Castilla</span>
              <span class="px-2.5 py-0.5 rounded-full bg-indigo-100 text-indigo-800 text-xs font-bold">Directiva Vigente</span>
            </div>
            <p class="text-sm text-slate-700 leading-relaxed">
              Cuenta con <strong>Directiva de Gestión Documental</strong>, Mesa de Partes Digital, consulta de estado de trámite, PTE, registro de visitas y TUPA en Gob.pe.
            </p>
            <div class="p-3 rounded-lg bg-white border border-indigo-200 text-xs text-slate-700">
              <strong>En implementación:</strong> El despliegue del MGD está en proceso y la <strong>firma digital</strong> está en proceso de implementación.
            </div>
          </div>
        </div>
      </div>

      <!-- Bloque 2: Recursos Humanos -->
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">2</span>
            <h3 class="font-display font-bold text-lg text-navy-900">Recursos Humanos y Cultura Organizacional</h3>
          </div>
          <span class="text-xs font-semibold text-slate-500">Gobernanza digital, dotación TI y competencias del personal</span>
        </div>
        <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- Colán -->
          <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-2.5">
            <span class="font-display font-bold text-colan text-base block">M.D. de Colán</span>
            <p class="text-sm text-slate-700 leading-relaxed">
              Integra la <strong>Unidad de Recursos Humanos</strong> en el Comité de Gobierno Digital; el diagnóstico general reporta <strong>cultura orientada al papel</strong> y competencias digitales variables en el personal.
            </p>
          </div>
          <!-- Tambogrande -->
          <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-2.5">
            <span class="font-display font-bold text-tambo text-base block">M.D. de Tambogrande</span>
            <p class="text-sm text-slate-700 leading-relaxed">
              Integra la <strong>Oficina de Recursos Humanos</strong> en el Comité de Gobierno y Transformación Digital; identifica <strong>baja cultura digital y resistencia al cambio</strong> en colaboradores.
            </p>
          </div>
          <!-- Castilla -->
          <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-2.5">
            <span class="font-display font-bold text-castilla text-base block">M.D. de Castilla</span>
            <p class="text-sm text-slate-700 leading-relaxed">
              Integra la <strong>Oficina de Recursos Humanos</strong> en el Comité; la ODT cuenta con <strong>jefatura (1), personal técnico, secretaria y locadores (5)</strong>, y se reporta baja cultura digital en colaboradores (alta rotación de locadores).
            </p>
          </div>
        </div>
      </div>

      <!-- Bloque 3: Logística, Abastecimiento y Patrimonio -->
      <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-hidden">
        <div class="bg-slate-50 px-6 py-4 border-b border-slate-200 flex items-center justify-between">
          <div class="flex items-center gap-3">
            <span class="w-8 h-8 rounded-lg bg-navy-900 text-white font-display font-bold text-sm flex items-center justify-center">3</span>
            <h3 class="font-display font-bold text-lg text-navy-900">Logística, Abastecimiento, Patrimonio y Presupuesto TI</h3>
          </div>
          <span class="text-xs font-semibold text-slate-500">Sistemas administrativos y ejecución financiera</span>
        </div>
        <div class="p-6 grid grid-cols-1 lg:grid-cols-3 gap-5">
          <!-- Colán -->
          <div data-muni="colan" class="muni-card rounded-xl border border-colan-border bg-colan-light/40 p-5 space-y-3">
            <span class="font-display font-bold text-colan text-base block">M.D. de Colán</span>
            <p class="text-sm text-slate-700 leading-relaxed">
              Cuenta con <strong>Oficina General de Administración</strong>. Opera Sistema de Almacén y Logística y SIAF (sin interoperabilidad declarada ni firma digital en almacén/logística).
            </p>
            <div class="p-3 rounded-lg bg-rose-50 border border-rose-200 text-xs text-rose-900">
              <strong>Limitación presupuestal:</strong> Señala ausencia de presupuesto asignado a Sistemas para transformación digital y falta de estimación de mantenimiento anual.
            </div>
          </div>

          <!-- Tambogrande -->
          <div data-muni="tambogrande" class="muni-card rounded-xl border border-tambo-border bg-tambo-light/40 p-5 space-y-3">
            <span class="font-display font-bold text-tambo text-base block">M.D. de Tambogrande</span>
            <p class="text-sm text-slate-700 leading-relaxed">
              Cuenta con <strong>Oficina General de Administración y Finanzas</strong> (Abastecimiento y Patrimonio, Contabilidad, Tesorería, y subunidades de Bienes Patrimoniales y Almacén).
            </p>
            <div class="p-3 rounded-lg bg-white border border-tambo-border text-xs text-slate-700">
              Opera <strong>Sistema Planilla V3</strong> (escritorio, sin firma digital), con presupuesto estimado para el portafolio de proyectos condicionado a programación anual/POI.
            </div>
          </div>

          <!-- Castilla -->
          <div data-muni="castilla" class="muni-card rounded-xl border border-castilla-border bg-castilla-light/40 p-5 space-y-3">
            <span class="font-display font-bold text-castilla text-base block">M.D. de Castilla</span>
            <p class="text-sm text-slate-700 leading-relaxed">
              Cuenta con <strong>Oficina General de Administración y Finanzas</strong> (Abastecimientos y Control Patrimonial, Contabilidad y Costas, Tesorería). Opera <strong>SIGA MEF</strong> (23.01.00, 50 licencias), <strong>SIAF-SP</strong> (23.02.01, 30 licencias), <strong>Planilla V3</strong> (7 licencias) e <strong>Inventario V.1</strong> (2 licencias).
            </p>
            <!-- Indicador destacado con barra de progreso -->
            <div class="p-3.5 rounded-xl bg-white border-2 border-indigo-200 shadow-xs space-y-2">
              <div class="flex items-center justify-between text-xs">
                <span class="font-bold text-navy-900">Ejecución SIAF 2023 • Meta 0057 (ODT)</span>
                <span class="px-2 py-0.5 rounded-full bg-emerald-100 text-emerald-800 font-extrabold">90.02%</span>
              </div>
              <div class="w-full h-3 bg-slate-100 rounded-full overflow-hidden">
                <div class="h-full bg-gradient-to-r from-indigo-600 to-teal-500 rounded-full" style="width: 90.02%;"></div>
              </div>
              <div class="flex items-center justify-between text-xs text-slate-600">
                <span>Devengado: <strong class="text-navy-900">S/ 846,882.13</strong></span>
                <span>PIM: <strong class="text-navy-900">S/ 940,741.00</strong></span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ============================================================================
         MÓDULO 4: DIAGNÓSTICO FODA INTEGRAL + RESUMEN ESTRATÉGICO
         ============================================================================ -->
    <section id="slide-4" class="slide-panel hidden space-y-6">
      <!-- Encabezado y Selector de Vista FODA -->
      <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
        <div>
          <span class="text-xs font-bold uppercase tracking-wider text-teal-600">Módulo 04 • Análisis Estratégico Situacional</span>
          <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-navy-900 mt-1">
            Diagnóstico FODA Integral y Resumen Estratégico
          </h2>
          <p class="text-slate-600 text-sm sm:text-base mt-1">
            Comparación matricial de factores internos (Fortalezas/Debilidades) y externos (Oportunidades/Amenazas) en dos dimensiones.
          </p>
        </div>

        <!-- Selector Pestaña A vs Pestaña B -->
        <div class="flex flex-wrap gap-2 bg-slate-100 p-1.5 rounded-2xl border border-slate-200 shrink-0">
          <button type="button" id="fodaTabTechBtn" onclick="setFodaTab('tech')"
            class="px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-navy-900 text-white shadow transition">
            A. FODA Tecnológico + Resumen
          </button>
          <button type="button" id="fodaTabAdminBtn" onclick="setFodaTab('admin')"
            class="px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold text-slate-700 hover:bg-white/80 transition">
            B. FODA Administrativo y MGD
          </button>
        </div>
      </div>

      <!-- ==================== PESTAÑA A: FODA TECNOLÓGICO + RESUMEN ESTRATÉGICO ==================== -->
      <div id="fodaTechPanel" class="space-y-6">
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-x-auto">
          <table class="w-full text-left border-collapse min-w-[920px]">
            <thead>
              <tr class="text-white text-xs uppercase tracking-wider">
                <th class="p-4 w-44 bg-navy-900 font-bold">Dimensión FODA</th>
                <th data-muni="colan" class="muni-col p-4 bg-colan font-bold">M.D. de Colán</th>
                <th data-muni="tambogrande" class="muni-col p-4 bg-tambo font-bold">M.D. de Tambogrande</th>
                <th data-muni="castilla" class="muni-col p-4 bg-castilla font-bold">M.D. de Castilla</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-sm">
              <!-- Fortalezas -->
              <tr>
                <td class="p-4 bg-emerald-600 text-white font-display font-bold align-top">
                  <span class="block text-base">Fortalezas</span>
                  <span class="text-[11px] font-normal text-emerald-100">Internas positivas</span>
                </td>
                <td data-muni="colan" class="muni-col p-4 bg-emerald-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Disponibilidad de 62 equipos de cómputo.</li>
                    <li>Dos servidores físicos HP ProLiant.</li>
                    <li>Equipamiento de protección eléctrica (UPS).</li>
                    <li>Licencias de ofimática y AutoCAD.</li>
                  </ul>
                </td>
                <td data-muni="tambogrande" class="muni-col p-4 bg-emerald-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Data Center propio.</li>
                    <li>Disponibilidad de 244 equipos de cómputo.</li>
                    <li>Internet simétrico de 200 Mbps.</li>
                    <li>Interconexión de 11 sedes institucionales.</li>
                    <li>500 licencias de antivirus ESET NOD32.</li>
                  </ul>
                </td>
                <td data-muni="castilla" class="muni-col p-4 bg-emerald-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Mayor cantidad de equipos de cómputo (292).</li>
                    <li>Siete servidores en operación.</li>
                    <li>Amplia infraestructura de conectividad inalámbrica.</li>
                    <li>Sistemas administrativos SIGA MEF y SIAF-SP.</li>
                  </ul>
                </td>
              </tr>

              <!-- Debilidades -->
              <tr>
                <td class="p-4 bg-amber-600 text-white font-display font-bold align-top">
                  <span class="block text-base">Debilidades</span>
                  <span class="text-[11px] font-normal text-amber-100">Internas negativas</span>
                </td>
                <td data-muni="colan" class="muni-col p-4 bg-amber-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Ausencia de un Data Center estandarizado.</li>
                    <li>Menor disponibilidad de recursos informáticos.</li>
                    <li>Dependencia de una conexión mediante radioenlace.</li>
                    <li>Capacidad de procesamiento y almacenamiento por evaluar.</li>
                  </ul>
                </td>
                <td data-muni="tambogrande" class="muni-col p-4 bg-amber-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Presencia de Windows Server 2012 (sin soporte vigente).</li>
                    <li>Reducida cantidad de licencias de ofimática respecto al número de computadoras.</li>
                    <li>Necesidad de renovación de cámaras de videovigilancia.</li>
                  </ul>
                </td>
                <td data-muni="castilla" class="muni-col p-4 bg-amber-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Ancho de banda de 60 Mbps en la sede principal.</li>
                    <li>Equipos con Windows 10 Pro que requieren verificar su soporte.</li>
                    <li>Necesidad de ampliar la capacidad del Data Center.</li>
                  </ul>
                </td>
              </tr>

              <!-- Oportunidades -->
              <tr>
                <td class="p-4 bg-sky-700 text-white font-display font-bold align-top">
                  <span class="block text-base">Oportunidades</span>
                  <span class="text-[11px] font-normal text-sky-100">Externas positivas</span>
                </td>
                <td data-muni="colan" class="muni-col p-4 bg-sky-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Acceso a tecnologías de computación en la nube.</li>
                    <li>Políticas nacionales de transformación digital.</li>
                    <li>Convenios interinstitucionales para el fortalecimiento tecnológico.</li>
                    <li>Disponibilidad de nuevas tecnologías de conectividad.</li>
                  </ul>
                </td>
                <td data-muni="tambogrande" class="muni-col p-4 bg-sky-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Acceso a plataformas de interoperabilidad del Estado.</li>
                    <li>Desarrollo de tecnologías de inteligencia artificial y automatización.</li>
                    <li>Disponibilidad de programas de capacitación digital.</li>
                    <li>Avances en soluciones de ciberseguridad.</li>
                  </ul>
                </td>
                <td data-muni="castilla" class="muni-col p-4 bg-sky-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Avances tecnológicos en análisis de datos e inteligencia artificial.</li>
                    <li>Disponibilidad de tecnologías para implementar IPv6.</li>
                    <li>Acceso a soluciones de almacenamiento y procesamiento escalables.</li>
                    <li>Integración con plataformas digitales del Estado.</li>
                  </ul>
                </td>
              </tr>

              <!-- Amenazas -->
              <tr>
                <td class="p-4 bg-purple-800 text-white font-display font-bold align-top">
                  <span class="block text-base">Amenazas</span>
                  <span class="text-[11px] font-normal text-purple-200">Externas negativas</span>
                </td>
                <td data-muni="colan" class="muni-col p-4 bg-purple-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Incremento de los ataques informáticos.</li>
                    <li>Interrupciones eléctricas y de telecomunicaciones.</li>
                    <li>Rápida obsolescencia tecnológica.</li>
                    <li>Restricciones presupuestarias externas.</li>
                  </ul>
                </td>
                <td data-muni="tambogrande" class="muni-col p-4 bg-purple-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Ataques informáticos que afecten las sedes interconectadas.</li>
                    <li>Aparición de nuevas vulnerabilidades informáticas.</li>
                    <li>Incremento de los costos de licenciamiento.</li>
                    <li>Fenómenos naturales que afecten la infraestructura.</li>
                  </ul>
                </td>
                <td data-muni="castilla" class="muni-col p-4 bg-purple-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Incremento de amenazas contra bases de datos institucionales.</li>
                    <li>Ataques de ransomware y robo de información.</li>
                    <li>Rápida evolución de las tecnologías.</li>
                    <li>Incremento de los costos de mantenimiento y renovación.</li>
                  </ul>
                </td>
              </tr>
            </tbody>
          </table>
        </div>

        <!-- Cuadro Resumen Estratégico -->
        <div class="bg-white rounded-2xl border-2 border-amber-300 shadow-sm overflow-hidden">
          <div class="bg-gradient-to-r from-navy-900 to-navy-800 px-6 py-4 flex items-center justify-between">
            <div class="flex items-center gap-2.5">
              <span class="w-3 h-3 rounded-full bg-amber-400"></span>
              <h3 class="font-display font-bold text-lg text-white">Cuadro de Resumen Estratégico</h3>
            </div>
            <span class="text-xs font-semibold text-amber-300">Síntesis Ejecutiva Comparada</span>
          </div>
          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse min-w-[760px]">
              <thead>
                <tr class="bg-slate-100 text-navy-900 text-xs uppercase tracking-wider border-b border-slate-200">
                  <th class="p-4 font-bold">Municipalidad</th>
                  <th class="p-4 font-bold text-emerald-800">Principal Fortaleza</th>
                  <th class="p-4 font-bold text-rose-800">Principal Debilidad</th>
                  <th class="p-4 font-bold text-amber-800">Prioridad Estratégica</th>
                </tr>
              </thead>
              <tbody class="divide-y divide-slate-200 text-sm">
                <tr data-muni="colan" class="muni-col">
                  <td class="p-4 font-display font-bold text-colan">Colán</td>
                  <td class="p-4 text-slate-700">Infraestructura tecnológica básica.</td>
                  <td class="p-4 text-slate-700">Ausencia de un Data Center estandarizado.</td>
                  <td class="p-4 font-semibold text-navy-900 bg-amber-50/50">Fortalecimiento de la infraestructura y continuidad operativa.</td>
                </tr>
                <tr data-muni="tambogrande" class="muni-col">
                  <td class="p-4 font-display font-bold text-tambo">Tambogrande</td>
                  <td class="p-4 text-slate-700">Data Center propio y conectividad institucional.</td>
                  <td class="p-4 text-slate-700">Sistemas operativos antiguos (Windows Server 2012).</td>
                  <td class="p-4 font-semibold text-navy-900 bg-amber-50/50">Modernización tecnológica y ciberseguridad.</td>
                </tr>
                <tr data-muni="castilla" class="muni-col">
                  <td class="p-4 font-display font-bold text-castilla">Castilla</td>
                  <td class="p-4 text-slate-700">Mayor disponibilidad de equipos y servidores.</td>
                  <td class="p-4 text-slate-700">Necesidad de optimizar la conectividad y capacidad.</td>
                  <td class="p-4 font-semibold text-navy-900 bg-amber-50/50">Integración, escalabilidad y seguridad tecnológica.</td>
                </tr>
              </tbody>
            </table>
          </div>
        </div>
      </div>

      <!-- ==================== PESTAÑA B: FODA ADMINISTRATIVO Y GESTIÓN DOCUMENTAL ==================== -->
      <div id="fodaAdminPanel" class="hidden">
        <div class="bg-white rounded-2xl border border-slate-200 shadow-sm overflow-x-auto">
          <table class="w-full text-left border-collapse min-w-[920px]">
            <thead>
              <tr class="text-white text-xs uppercase tracking-wider">
                <th class="p-4 w-44 bg-navy-900 font-bold">Dimensión FODA</th>
                <th data-muni="colan" class="muni-col p-4 bg-colan font-bold">M.D. de Colán</th>
                <th data-muni="tambogrande" class="muni-col p-4 bg-tambo font-bold">M.D. de Tambogrande</th>
                <th data-muni="castilla" class="muni-col p-4 bg-castilla font-bold">M.D. de Castilla</th>
              </tr>
            </thead>
            <tbody class="divide-y divide-slate-200 text-sm">
              <!-- Fortalezas -->
              <tr>
                <td class="p-4 bg-emerald-600 text-white font-display font-bold align-top">
                  <span class="block text-base">Fortalezas</span>
                  <span class="text-[11px] font-normal text-emerald-100">Factores internos positivos</span>
                </td>
                <td data-muni="colan" class="muni-col p-4 bg-emerald-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Mesa de Partes Virtual en Facilita Perú.</li>
                    <li>Portal de Transparencia Estándar y presencia en Gob.pe.</li>
                    <li>Integración de la Unidad de Recursos Humanos en el Comité de Gobierno Digital.</li>
                  </ul>
                </td>
                <td data-muni="tambogrande" class="muni-col p-4 bg-emerald-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Mesa de Partes Digital (desde 2023) y buzón electrónico.</li>
                    <li>Libro de reclamaciones, denuncias y acceso a información pública.</li>
                    <li>Seguimiento de trámites en Gob.pe y SIAP.</li>
                    <li>Oficina de Recursos Humanos en el Comité de Transformación Digital.</li>
                  </ul>
                </td>
                <td data-muni="castilla" class="muni-col p-4 bg-emerald-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Directiva de Gestión Documental y Mesa de Partes Digital.</li>
                    <li>Consulta de estado de trámite, PTE, registro de visitas y TUPA en Gob.pe.</li>
                    <li>Oficina de Recursos Humanos y ODT con jefatura y personal técnico.</li>
                  </ul>
                </td>
              </tr>

              <!-- Oportunidades -->
              <tr>
                <td class="p-4 bg-amber-500 text-white font-display font-bold align-top">
                  <span class="block text-base">Oportunidades</span>
                  <span class="text-[11px] font-normal text-amber-100">Factores externos positivos</span>
                </td>
                <td data-muni="colan" class="muni-col p-4 bg-amber-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Implementar el Modelo de Gestión Documental (MGD) y catálogo de servicios digitales.</li>
                    <li>Asignar presupuesto para transformación digital.</li>
                    <li>Fortalecer competencias digitales del personal.</li>
                  </ul>
                </td>
                <td data-muni="tambogrande" class="muni-col p-4 bg-amber-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Digitalizar procesos y consolidar el MGD.</li>
                    <li>Acceder a financiamiento (POI/PpR) para modernización y proyectos TI.</li>
                    <li>Reducir tiempos de atención y mejorar la satisfacción ciudadana.</li>
                  </ul>
                </td>
                <td data-muni="castilla" class="muni-col p-4 bg-amber-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Culminar la implementación del MGD y la firma digital.</li>
                    <li>Escalar el uso de SIGA MEF, SIAF-SP y Planilla V3.</li>
                    <li>Optimizar la gestión de abastecimiento, patrimonio e inventario con trazabilidad digital.</li>
                  </ul>
                </td>
              </tr>

              <!-- Debilidades -->
              <tr>
                <td class="p-4 bg-rose-600 text-white font-display font-bold align-top">
                  <span class="block text-base">Debilidades</span>
                  <span class="text-[11px] font-normal text-rose-100">Factores internos negativos</span>
                </td>
                <td data-muni="colan" class="muni-col p-4 bg-rose-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>No cuenta con Manual de Gestión de Procesos ni catálogo de servicios digitales.</li>
                    <li>MGD por iniciar y persistencia de cultura orientada al papel.</li>
                    <li>No declara interoperabilidad ni firma digital en almacén/logística.</li>
                    <li>Sin presupuesto asignado para sistemas.</li>
                  </ul>
                </td>
                <td data-muni="tambogrande" class="muni-col p-4 bg-rose-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>No cuenta con procesos digitalizados.</li>
                    <li>MGD en proceso de implementación.</li>
                    <li>Baja cultura digital y resistencia al cambio.</li>
                    <li>Planilla V3 sin firma digital.</li>
                    <li>Presupuesto estimado para proyectos condicionado al POI.</li>
                  </ul>
                </td>
                <td data-muni="castilla" class="muni-col p-4 bg-rose-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Despliegue del MGD en proceso.</li>
                    <li>Firma digital en proceso de implementación.</li>
                    <li>Limitada dotación de personal (1 jefatura y 5 locadores).</li>
                    <li>Reporte de baja cultura digital en colaboradores.</li>
                  </ul>
                </td>
              </tr>

              <!-- Amenazas -->
              <tr>
                <td class="p-4 bg-indigo-900 text-white font-display font-bold align-top">
                  <span class="block text-base">Amenazas</span>
                  <span class="text-[11px] font-normal text-indigo-200">Factores externos negativos</span>
                </td>
                <td data-muni="colan" class="muni-col p-4 bg-indigo-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Rezago en la transformación digital frente a otras municipalidades.</li>
                    <li>Riesgo de observaciones por falta de procesos y controles digitales.</li>
                    <li>Dependencia de recursos presupuestales limitados.</li>
                  </ul>
                </td>
                <td data-muni="tambogrande" class="muni-col p-4 bg-indigo-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Posibles retrasos en la ejecución de proyectos por restricciones presupuestales.</li>
                    <li>Incremento de reclamos ciudadanos si no se consolida la digitalización.</li>
                    <li>Brecha de competencias digitales del personal.</li>
                  </ul>
                </td>
                <td data-muni="castilla" class="muni-col p-4 bg-indigo-50/40 align-top">
                  <ul class="space-y-1.5 text-slate-700 list-disc pl-4">
                    <li>Riesgo de incumplimiento de plazos en la implementación del MGD y firma digital.</li>
                    <li>Alta rotación de personal (locadores) que dificulta la continuidad de la transformación digital.</li>
                    <li>Exigencias normativas crecientes en control patrimonial, abastecimiento y transparencia.</li>
                  </ul>
                </td>
              </tr>
            </tbody>
          </table>
        </div>
      </div>
    </section>

    <!-- ============================================================================
         MÓDULO 5: BRECHAS CRÍTICAS — ¿QUÉ ESTÁ FALTANDO IMPLEMENTAR EN ESTOS PDG?
         ============================================================================ -->
    <section id="slide-5" class="slide-panel hidden space-y-6">
      <!-- Encabezado -->
      <div class="bg-gradient-to-r from-navy-900 via-navy-800 to-teal-900 text-white rounded-2xl p-6 sm:p-8 shadow-md">
        <span class="text-xs font-bold uppercase tracking-wider text-amber-300">Módulo 05 • Prospectiva y Gobernanza Digital</span>
        <h2 class="font-display font-extrabold text-2xl sm:text-3xl mt-1">
          ¿Qué está faltando implementar en estos Planes de Gobierno Digital (PGD)?
        </h2>
        <p class="text-slate-200 text-sm sm:text-base mt-2 max-w-4xl">
          Tres pilares estratégicos indispensables para cerrar brechas estructurales, eliminar "islas de información" y cumplir con estándares nacionales e internacionales de transformación digital pública.
        </p>
      </div>

      <!-- 3 Pilares Estratégicos -->
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">

        <!-- PILAR 1: Servicios Inteligentes e Interoperables -->
        <article class="bg-white rounded-2xl border border-slate-200 shadow-sm flex flex-col overflow-hidden">
          <div class="bg-blue-600 text-white p-5">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-0.5 rounded-full bg-white/20 text-xs font-bold">PILAR 01</span>
              <svg class="w-6 h-6 text-blue-100" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M8 9l3 3-3 3m5 0h3M5 20h14a2 2 0 002-2V6a2 2 0 00-2-2H5a2 2 0 00-2 2v12a2 2 0 002 2z"/></svg>
            </div>
            <h3 class="font-display font-bold text-xl mt-3">Servicios Inteligentes e Interoperables</h3>
          </div>

          <div class="p-6 space-y-4 flex-1 flex flex-col justify-between">
            <div class="space-y-4">
              <!-- Subbloque 1.1 -->
              <div class="p-4 rounded-xl bg-blue-50/60 border border-blue-200/80 space-y-2">
                <h4 class="font-display font-bold text-navy-900 text-sm sm:text-base flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-blue-600"></span>
                  Interoperabilidad Real
                </h4>
                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
                  Ninguna municipalidad debería pedir al ciudadano documentos que ya obran en poder del Estado (copias de DNI, fichas RUC, partidas registrales o antecedentes). Es indispensable integrar los sistemas internos (tributación, licencias, registro civil, programas sociales) con la <strong>Plataforma Nacional de Interoperabilidad (PIDE)</strong> mediante arquitecturas modulares basadas en <strong>APIs abiertas (OpenAPI / GovStack)</strong>, como en las <em>"islas de información"</em> detectadas en los diagnósticos de Colán y Tambogrande.
                </p>
              </div>

              <!-- Subbloque 1.2 -->
              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
                <h4 class="font-display font-bold text-navy-900 text-sm sm:text-base flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-blue-600"></span>
                  Automatización Responsable e IA Ética
                </h4>
                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
                  Incorporar asistentes virtuales de orientación ciudadana, clasificación automática de expedientes y analítica predictiva para focalizar servicios (limpieza pública, seguridad ciudadana o recaudación), siempre bajo marcos de auditoría, transparencia algorítmica y supervisión humana.
                </p>
              </div>
            </div>

            <!-- Tags de estándares -->
            <div class="pt-3 border-t border-slate-100 flex flex-wrap gap-1.5">
              <span class="px-2.5 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold">PIDE</span>
              <span class="px-2.5 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold">OpenAPI</span>
              <span class="px-2.5 py-1 rounded-md bg-blue-100 text-blue-900 text-xs font-bold">GovStack</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-200 text-slate-800 text-xs font-bold">IA Ética</span>
            </div>
          </div>
        </article>

        <!-- PILAR 2: Acceso a la Información y Transparencia Proactiva -->
        <article class="bg-white rounded-2xl border border-slate-200 shadow-sm flex flex-col overflow-hidden">
          <div class="bg-teal-600 text-white p-5">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-0.5 rounded-full bg-white/20 text-xs font-bold">PILAR 02</span>
              <svg class="w-6 h-6 text-teal-100" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12h6m-6 4h6m2 5H7a2 2 0 01-2-2V5a2 2 0 012-2h5.586a1 1 0 01.707.293l5.414 5.414a1 1 0 01.293.707V19a2 2 0 01-2 2z"/></svg>
            </div>
            <h3 class="font-display font-bold text-xl mt-3">Acceso a la Información y Transparencia Proactiva</h3>
          </div>

          <div class="p-6 space-y-4 flex-1 flex flex-col justify-between">
            <div class="space-y-4">
              <!-- Subbloque 2.1 -->
              <div class="p-4 rounded-xl bg-teal-50/60 border border-teal-200/80 space-y-2">
                <h4 class="font-display font-bold text-navy-900 text-sm sm:text-base flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-teal-600"></span>
                  Datos Abiertos por Diseño y en Tiempo Real
                </h4>
                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
                  Más allá de cumplir con el Portal de Transparencia Estándar (PTE), las entidades deben publicar automáticamente conjuntos de datos estructurados y legibles por máquina (<strong>CSV, JSON, GeoJSON</strong>) bajo estándares internacionales (<strong>W3C DCAT</strong> e <strong>International Open Data Charter</strong>): ejecución presupuestal diaria, contrataciones, avance físico de obras, licencias otorgadas, catastro georreferenciado e indicadores ambientales.
                </p>
              </div>

              <!-- Subbloque 2.2 -->
              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
                <h4 class="font-display font-bold text-navy-900 text-sm sm:text-base flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-teal-600"></span>
                  Gestión Documental Electrónica y Preservación Archivística
                </h4>
                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
                  Implementar integralmente el <strong>Modelo de Gestión Documental (D.L. 1310)</strong> complementado con estándares internacionales de archivo electrónico (<strong>ISO 15489</strong> e <strong>ISO 16175</strong>). Permite que el ciudadano rastree en tiempo real el estado de su expediente y asegura memoria institucional digital íntegra y verificable a largo plazo sin depender del papel.
                </p>
              </div>
            </div>

            <!-- Tags de estándares -->
            <div class="pt-3 border-t border-slate-100 flex flex-wrap gap-1.5">
              <span class="px-2.5 py-1 rounded-md bg-teal-100 text-teal-900 text-xs font-bold">W3C DCAT</span>
              <span class="px-2.5 py-1 rounded-md bg-teal-100 text-teal-900 text-xs font-bold">CSV / JSON / GeoJSON</span>
              <span class="px-2.5 py-1 rounded-md bg-teal-100 text-teal-900 text-xs font-bold">D.L. 1310</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-200 text-slate-800 text-xs font-bold">ISO 15489 / 16175</span>
            </div>
          </div>
        </article>

        <!-- PILAR 3: Seguridad de la Información y Privacidad -->
        <article class="bg-white rounded-2xl border border-slate-200 shadow-sm flex flex-col overflow-hidden">
          <div class="bg-indigo-700 text-white p-5">
            <div class="flex items-center justify-between">
              <span class="px-2.5 py-0.5 rounded-full bg-white/20 text-xs font-bold">PILAR 03</span>
              <svg class="w-6 h-6 text-indigo-100" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
            </div>
            <h3 class="font-display font-bold text-xl mt-3">Seguridad de la Información y Privacidad</h3>
          </div>

          <div class="p-6 space-y-4 flex-1 flex flex-col justify-between">
            <div class="space-y-4">
              <!-- Subbloque 3.1 -->
              <div class="p-4 rounded-xl bg-indigo-50/60 border border-indigo-200/80 space-y-2">
                <h4 class="font-display font-bold text-navy-900 text-sm sm:text-base flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-indigo-600"></span>
                  Ciberseguridad Preventiva y Arquitectura Zero Trust
                </h4>
                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
                  Implementar Sistemas de Gestión de Seguridad de la Información actualizados (<strong>ISO/IEC 27001:2022</strong> y <strong>NIST CSF 2.0</strong>). Técnicamente exige: segmentación obligatoria de redes locales, autenticación multifactor (<strong>MFA</strong>) para todo funcionario, cifrado de comunicaciones (<strong>HTTPS/TLS</strong>), erradicación de sistemas operativos obsoletos (como servidores Windows Server 2012 sin soporte) y monitoreo continuo de vulnerabilidades.
                </p>
              </div>

              <!-- Subbloque 3.2 -->
              <div class="p-4 rounded-xl bg-slate-50 border border-slate-200 space-y-2">
                <h4 class="font-display font-bold text-navy-900 text-sm sm:text-base flex items-center gap-2">
                  <span class="w-2 h-2 rounded-full bg-indigo-600"></span>
                  Privacidad desde el Diseño (Privacy by Design)
                </h4>
                <p class="text-xs sm:text-sm text-slate-700 leading-relaxed">
                  Articular la <strong>Ley de Protección de Datos Personales (Ley N.º 29733)</strong> con la norma <strong>ISO/IEC 27701</strong>, aplicando control estricto de accesos por roles, anonimización de datos abiertos y trazabilidad de quién consulta información sensible (padrones de contribuyentes, beneficiarios de programas sociales como DEMUNA o Vaso de Leche, y actas de registro civil).
                </p>
              </div>
            </div>

            <!-- Tags de estándares -->
            <div class="pt-3 border-t border-slate-100 flex flex-wrap gap-1.5">
              <span class="px-2.5 py-1 rounded-md bg-indigo-100 text-indigo-900 text-xs font-bold">ISO/IEC 27001:2022</span>
              <span class="px-2.5 py-1 rounded-md bg-indigo-100 text-indigo-900 text-xs font-bold">NIST CSF 2.0</span>
              <span class="px-2.5 py-1 rounded-md bg-indigo-100 text-indigo-900 text-xs font-bold">Zero Trust / MFA</span>
              <span class="px-2.5 py-1 rounded-md bg-slate-200 text-slate-800 text-xs font-bold">Ley 29733 • ISO 27701</span>
            </div>
          </div>
        </article>

      </div>
    </section>

    <!-- ============================================================================
         MÓDULO 6: DIAGRAMA DE FLUJO FUNCIONAL — PROCESO DE REQUERIMIENTO <= 8 UIT
         ============================================================================ -->
    <section id="slide-6" class="slide-panel hidden space-y-6">
      <!-- Encabezado y Controles del Visor -->
      <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm space-y-4">
        <div class="flex flex-col lg:flex-row lg:items-center lg:justify-between gap-4">
          <div>
            <span class="text-xs font-bold uppercase tracking-wider text-blue-600">Punto 06 • Modelamiento BPMN de Procesos Municipales</span>
            <h2 class="font-display font-extrabold text-2xl sm:text-3xl text-navy-900 mt-1">
              Diagrama de Flujo Funcional: Proceso de Requerimiento ≤ 8 UIT
            </h2>
            <p class="text-slate-600 text-sm sm:text-base mt-1">
              Flujo inter-orgánico entre <strong>Área Usuaria, Gerencia Municipal, Administración y Finanzas, Logística y Presupuesto</strong> para contrataciones menores o iguales a 8 UIT.
            </p>
          </div>

          <!-- Controles de Zoom y Modal Pantalla Completa -->
          <div class="flex flex-wrap items-center gap-2 shrink-0">
            <div class="flex items-center bg-slate-100 p-1 rounded-xl border border-slate-200">
              <button type="button" onclick="adjustDiagramZoom(-0.15)" title="Alejar diagrama"
                class="px-2.5 py-1.5 rounded-lg text-xs font-bold text-navy-900 hover:bg-white transition">
                −
              </button>
              <span id="diagramZoomLabel" class="px-2.5 py-1 text-xs font-bold text-slate-700 min-w-[54px] text-center">
                100%
              </span>
              <button type="button" onclick="adjustDiagramZoom(0.15)" title="Acercar diagrama"
                class="px-2.5 py-1.5 rounded-lg text-xs font-bold text-navy-900 hover:bg-white transition">
                +
              </button>
              <button type="button" onclick="resetDiagramZoom()" title="Restablecer al 100%"
                class="ml-1 px-2.5 py-1.5 rounded-lg text-xs font-semibold bg-white text-navy-900 shadow-xs hover:bg-slate-50 transition">
                Ajustar 100%
              </button>
            </div>

            <button type="button" onclick="openDiagramModal()"
              class="px-3.5 py-2 rounded-xl text-xs font-bold bg-navy-900 hover:bg-navy-800 text-white shadow-sm transition flex items-center gap-1.5">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M4 8V4m0 0h4M4 4l5 5m11-1V4m0 0h-4m4 0l-5 5M4 16v4m0 0h4m-4 0l5-5m11 5l-5-5m5 5v-4m0 4h-4"/>
              </svg>
              Ampliar en Modal
            </button>
          </div>
        </div>

        <!-- Filtro de Resaltado por Carril / Área -->
        <div class="flex flex-wrap items-center gap-2 pt-3 border-t border-slate-100 text-xs">
          <span class="font-bold text-slate-500 uppercase tracking-wider mr-1">Resaltar Carril:</span>
          <button type="button" data-lane-btn="all" onclick="setDiagramLaneFocus('all')"
            class="lane-btn px-3 py-1.5 rounded-lg font-bold bg-navy-900 text-white shadow-xs transition">
            Todos los Carriles (5)
          </button>
          <button type="button" data-lane-btn="usuaria" onclick="setDiagramLaneFocus('usuaria')"
            class="lane-btn px-3 py-1.5 rounded-lg font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            1. Área Usuaria
          </button>
          <button type="button" data-lane-btn="gerencia" onclick="setDiagramLaneFocus('gerencia')"
            class="lane-btn px-3 py-1.5 rounded-lg font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            2. Gerencia Municipal
          </button>
          <button type="button" data-lane-btn="gaf" onclick="setDiagramLaneFocus('gaf')"
            class="lane-btn px-3 py-1.5 rounded-lg font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            3. Gerencia de Admin. y Finanzas
          </button>
          <button type="button" data-lane-btn="logistica" onclick="setDiagramLaneFocus('logistica')"
            class="lane-btn px-3 py-1.5 rounded-lg font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            4. Logística
          </button>
          <button type="button" data-lane-btn="presupuesto" onclick="setDiagramLaneFocus('presupuesto')"
            class="lane-btn px-3 py-1.5 rounded-lg font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition">
            5. Presupuesto
          </button>
        </div>
      </div>

      <!-- Contenedor Scrollable del Diagrama Vectorial SVG BPMN Swimlane -->
      <div class="bg-white rounded-2xl border-2 border-slate-200 shadow-sm overflow-auto p-3 sm:p-5">
        <div id="bpmnZoomWrapper" class="origin-top-left transition-transform duration-200" style="width: 100%; min-width: 1040px;">
          <svg id="bpmnViewport" data-lane-focus="all" viewBox="0 0 1320 900" class="w-full h-auto block select-none bg-white border border-slate-400 rounded-lg" xmlns="http://www.w3.org/2000/svg">
            <defs>
              <marker id="arrowHead" markerWidth="9" markerHeight="7" refX="8" refY="3.5" orient="auto">
                <polygon points="0 0, 9 3.5, 0 7" fill="#0F172A" />
              </marker>
            </defs>

            <!-- ==================== CARRILES (SWIMLANES) ==================== -->
            <!-- Carril 1: ÁREA USUARIA (y: 0..145) -->
            <g class="bpmn-lane" data-lane="usuaria">
              <rect x="0" y="0" width="1320" height="145" fill="#FFFFFF" stroke="#64748B" stroke-width="1.2"/>
              <rect x="0" y="0" width="44" height="145" fill="#F8FAFC" stroke="#64748B" stroke-width="1.2"/>
              <text x="22" y="72.5" font-family="Inter, sans-serif" font-size="11" font-weight="700" fill="#0F172A" text-anchor="middle" transform="rotate(-90 22 72.5)">ÁREA USUARIA</text>

              <!-- INICIO -->
              <ellipse cx="96" cy="72" rx="28" ry="20" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.8"/>
              <text x="96" y="76" font-family="Inter, sans-serif" font-size="10.5" font-weight="700" fill="#0F172A" text-anchor="middle">INICIO</text>

              <!-- Identifica la necesidad -->
              <rect x="152" y="42" width="84" height="60" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="194" y="68" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">Identifica la</text>
              <text x="194" y="83" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">necesidad</text>

              <!-- Elabora las EETT / TDR -->
              <rect x="262" y="42" width="84" height="60" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="304" y="68" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">Elabora las</text>
              <text x="304" y="83" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">EETT / TDR</text>

              <!-- Documento múltiple: TDR / EETT -->
              <g>
                <path d="M380,40 L452,40 L452,92 Q434,84 416,92 Q398,100 380,92 Z" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.4"/>
                <path d="M376,45 L448,45 L448,97 Q430,89 412,97 Q394,105 376,97 Z" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.4"/>
                <path d="M372,50 L444,50 L444,102 Q426,94 408,102 Q390,110 372,102 Z" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.7"/>
                <text x="408" y="77" font-family="Inter, sans-serif" font-size="10.5" font-weight="700" fill="#0F172A" text-anchor="middle">TDR / EETT</text>
              </g>

              <!-- Levantamiento de observaciones -->
              <rect x="488" y="40" width="96" height="64" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="536" y="68" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">Levantamiento de</text>
              <text x="536" y="83" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">observaciones</text>

              <!-- Verificación de las condiciones contractuales -->
              <rect x="1126" y="38" width="102" height="68" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="1177" y="62" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">Verificación de las</text>
              <text x="1177" y="76" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">condiciones</text>
              <text x="1177" y="90" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">contractuales</text>

              <!-- FIN -->
              <ellipse cx="1276" cy="72" rx="28" ry="20" fill="#FFFFFF" stroke="#0F172A" stroke-width="2.2"/>
              <text x="1276" y="76" font-family="Inter, sans-serif" font-size="10.5" font-weight="700" fill="#0F172A" text-anchor="middle">FIN</text>

              <!-- Flechas internas Carril 1 -->
              <line x1="124" y1="72" x2="150" y2="72" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
              <line x1="236" y1="72" x2="260" y2="72" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
              <line x1="346" y1="72" x2="370" y2="72" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
              <line x1="488" y1="72" x2="454" y2="72" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
              <line x1="1228" y1="72" x2="1246" y2="72" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
            </g>

            <!-- Carril 2: GERENCIA MUNICIPAL (y: 145..285) -->
            <g class="bpmn-lane" data-lane="gerencia">
              <rect x="0" y="145" width="1320" height="140" fill="#FFFFFF" stroke="#64748B" stroke-width="1.2"/>
              <rect x="0" y="145" width="44" height="140" fill="#F8FAFC" stroke="#64748B" stroke-width="1.2"/>
              <text x="22" y="215" font-family="Inter, sans-serif" font-size="10.5" font-weight="700" fill="#0F172A" text-anchor="middle" transform="rotate(-90 22 215)">GERENCIA MUNICIPAL</text>

              <!-- Aprobación del requerimiento -->
              <rect x="362" y="182" width="92" height="66" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="408" y="211" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">Aprobación del</text>
              <text x="408" y="226" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">requerimiento</text>
            </g>

            <!-- Carril 3: GERENCIA DE ADMINISTRACIÓN Y FINANZAS (y: 285..445) -->
            <g class="bpmn-lane" data-lane="gaf">
              <rect x="0" y="285" width="1320" height="160" fill="#FFFFFF" stroke="#64748B" stroke-width="1.2"/>
              <rect x="0" y="285" width="44" height="160" fill="#F8FAFC" stroke="#64748B" stroke-width="1.2"/>
              <text x="17" y="365" font-family="Inter, sans-serif" font-size="9.5" font-weight="700" fill="#0F172A" text-anchor="middle" transform="rotate(-90 17 365)">GERENCIA DE ADMINISTRACIÓN</text>
              <text x="31" y="365" font-family="Inter, sans-serif" font-size="9.5" font-weight="700" fill="#0F172A" text-anchor="middle" transform="rotate(-90 31 365)">Y FINANZAS</text>

              <!-- Autoriza iniciar el trámite para la contratación -->
              <rect x="362" y="330" width="92" height="72" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="408" y="355" font-family="Inter, sans-serif" font-size="10" font-weight="600" fill="#0F172A" text-anchor="middle">Autoriza iniciar el</text>
              <text x="408" y="369" font-family="Inter, sans-serif" font-size="10" font-weight="600" fill="#0F172A" text-anchor="middle">trámite para la</text>
              <text x="408" y="383" font-family="Inter, sans-serif" font-size="10" font-weight="600" fill="#0F172A" text-anchor="middle">contratación</text>

              <!-- Solicitar la disponibilidad presupuestal -->
              <rect x="812" y="330" width="96" height="72" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="860" y="356" font-family="Inter, sans-serif" font-size="10" font-weight="600" fill="#0F172A" text-anchor="middle">Solicitar la</text>
              <text x="860" y="370" font-family="Inter, sans-serif" font-size="10" font-weight="600" fill="#0F172A" text-anchor="middle">disponibilidad</text>
              <text x="860" y="384" font-family="Inter, sans-serif" font-size="10" font-weight="600" fill="#0F172A" text-anchor="middle">presupuestal</text>

              <!-- Autoriza la contratación -->
              <rect x="984" y="330" width="92" height="72" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="1030" y="362" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">Autoriza la</text>
              <text x="1030" y="377" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">contratación</text>
            </g>

            <!-- Carril 4: LOGÍSTICA (y: 445..760) -->
            <g class="bpmn-lane" data-lane="logistica">
              <rect x="0" y="445" width="1320" height="315" fill="#FFFFFF" stroke="#64748B" stroke-width="1.2"/>
              <rect x="0" y="445" width="44" height="315" fill="#F8FAFC" stroke="#64748B" stroke-width="1.2"/>
              <text x="22" y="602.5" font-family="Inter, sans-serif" font-size="11" font-weight="700" fill="#0F172A" text-anchor="middle" transform="rotate(-90 22 602.5)">LOGÍSTICA</text>

              <!-- Revisa las EETT / TDR -->
              <rect x="362" y="572" width="92" height="66" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="408" y="601" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">Revisa las EETT /</text>
              <text x="408" y="616" font-family="Inter, sans-serif" font-size="10.5" font-weight="600" fill="#0F172A" text-anchor="middle">TDR</text>

              <!-- Rombo de decisión: ¿Las EETT / TDR son conformes y está incluido en el CMN? -->
              <polygon points="536,562 602,605 536,648 470,605" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.7"/>
              <text x="536" y="594" font-family="Inter, sans-serif" font-size="9" font-weight="600" fill="#0F172A" text-anchor="middle">¿Las EETT /</text>
              <text x="536" y="605" font-family="Inter, sans-serif" font-size="9" font-weight="600" fill="#0F172A" text-anchor="middle">TDR son conformes y</text>
              <text x="536" y="616" font-family="Inter, sans-serif" font-size="9" font-weight="600" fill="#0F172A" text-anchor="middle">está incluido en el</text>
              <text x="536" y="627" font-family="Inter, sans-serif" font-size="9" font-weight="700" fill="#0F172A" text-anchor="middle">CMN?</text>

              <!-- Devolución para inclusión en el CMN o actualización de las EETT / TDR -->
              <rect x="486" y="460" width="100" height="72" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="536" y="479" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Devolución para</text>
              <text x="536" y="491" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">inclusión en el</text>
              <text x="536" y="503" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">CMN o</text>
              <text x="536" y="515" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">actualización de</text>
              <text x="536" y="527" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">las EETT / TDR</text>

              <!-- Identificación de proveedores y realiza el estudio de mercado -->
              <rect x="626" y="570" width="98" height="70" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="675" y="592" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Identificación de</text>
              <text x="675" y="604" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">proveedores y</text>
              <text x="675" y="616" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">realiza el estudio</text>
              <text x="675" y="628" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">de mercado</text>

              <!-- Evaluación de las propuestas de los postores -->
              <rect x="746" y="570" width="96" height="70" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="794" y="595" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Evaluación de las</text>
              <text x="794" y="608" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">propuestas de los</text>
              <text x="794" y="621" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">postores</text>

              <!-- Realización del cuadro comparativo y determinación de la cuantía de contratación -->
              <rect x="862" y="570" width="114" height="70" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="919" y="592" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Realización del cuadro</text>
              <text x="919" y="604" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">comparativo y determinación</text>
              <text x="919" y="616" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">de la cuantía de contratación</text>

              <!-- Genera la OS/OC o contrato según corresponda -->
              <rect x="1062" y="570" width="94" height="70" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="1109" y="595" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Genera la OS/OC</text>
              <text x="1109" y="608" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">o contrato según</text>
              <text x="1109" y="621" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">corresponda</text>

              <!-- Documento: Notificación de OC / OS u Contrato -->
              <g>
                <path d="M1066,674 L1152,674 L1152,734 Q1130,722 1109,734 Q1088,746 1066,734 Z" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
                <text x="1109" y="697" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Notificación de</text>
                <text x="1109" y="710" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">OC / OS u</text>
                <text x="1109" y="723" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Contrato</text>
              </g>

              <!-- Flechas internas Carril 4 -->
              <line x1="454" y1="605" x2="468" y2="605" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
              <!-- Rama NO -->
              <line x1="536" y1="562" x2="536" y2="534" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
              <rect x="525" y="541" width="22" height="14" fill="#FFFFFF"/>
              <text x="536" y="551" font-family="Inter, sans-serif" font-size="9.5" font-weight="700" fill="#B91C1C" text-anchor="middle">NO</text>
              <!-- Rama SÍ -->
              <line x1="602" y1="605" x2="624" y2="605" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
              <rect x="604" y="597" width="16" height="14" fill="#FFFFFF"/>
              <text x="612" y="608" font-family="Inter, sans-serif" font-size="9.5" font-weight="700" fill="#047857" text-anchor="middle">SÍ</text>

              <line x1="724" y1="605" x2="744" y2="605" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
              <line x1="842" y1="605" x2="860" y2="605" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
              <line x1="1109" y1="640" x2="1109" y2="672" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
            </g>

            <!-- Carril 5: PRESUPUESTO (y: 760..900) -->
            <g class="bpmn-lane" data-lane="presupuesto">
              <rect x="0" y="760" width="1320" height="140" fill="#FFFFFF" stroke="#64748B" stroke-width="1.2"/>
              <rect x="0" y="760" width="44" height="140" fill="#F8FAFC" stroke="#64748B" stroke-width="1.2"/>
              <text x="22" y="830" font-family="Inter, sans-serif" font-size="11" font-weight="700" fill="#0F172A" text-anchor="middle" transform="rotate(-90 22 830)">PRESUPUESTO</text>

              <!-- Evalúa marco presupuestal -->
              <rect x="900" y="794" width="96" height="68" rx="5" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
              <text x="948" y="823" font-family="Inter, sans-serif" font-size="10" font-weight="600" fill="#0F172A" text-anchor="middle">Evalúa marco</text>
              <text x="948" y="838" font-family="Inter, sans-serif" font-size="10" font-weight="600" fill="#0F172A" text-anchor="middle">presupuestal</text>

              <!-- Documento: Certificación y Previsión Presupuestal -->
              <g>
                <path d="M1022,794 L1106,794 L1106,856 Q1085,844 1064,856 Q1043,868 1022,856 Z" fill="#FFFFFF" stroke="#0F172A" stroke-width="1.6"/>
                <text x="1064" y="818" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Certificación y</text>
                <text x="1064" y="831" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Previsión</text>
                <text x="1064" y="844" font-family="Inter, sans-serif" font-size="9.5" font-weight="600" fill="#0F172A" text-anchor="middle">Presupuestal</text>
              </g>

              <!-- Flecha interna Carril 5 -->
              <line x1="996" y1="828" x2="1020" y2="828" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
            </g>

            <!-- ==================== FLUJOS VERTICALES ENTRE CARRILES ==================== -->
            <!-- 1. TDR/EETT (Carril 1) -> Aprobación del requerimiento (Carril 2) -->
            <line x1="408" y1="106" x2="408" y2="180" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>

            <!-- 2. Aprobación del requerimiento (Carril 2) -> Autoriza iniciar trámite (Carril 3) -->
            <line x1="408" y1="248" x2="408" y2="328" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>

            <!-- 3. Autoriza iniciar trámite (Carril 3) -> Revisa las EETT / TDR (Carril 4) -->
            <line x1="408" y1="402" x2="408" y2="570" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>

            <!-- 4. Devolución CMN/EETT (Carril 4) -> Levantamiento de observaciones (Carril 1) -->
            <line x1="536" y1="460" x2="536" y2="106" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>

            <!-- 5. Cuadro comparativo (Carril 4) -> Solicitar disponibilidad presupuestal (Carril 3) -->
            <polyline points="860,570 860,404" fill="none" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>

            <!-- 6. Solicitar disponibilidad presupuestal (Carril 3) -> Evalúa marco presupuestal (Carril 5) -->
            <polyline points="908,366 948,366 948,792" fill="none" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>

            <!-- 7. Certificación y Previsión Presupuestal (Carril 5) -> Autoriza la contratación (Carril 3) -->
            <line x1="1030" y1="794" x2="1030" y2="404" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>

            <!-- 8. Autoriza la contratación (Carril 3) -> Genera la OS/OC o contrato (Carril 4) -->
            <polyline points="1076,366 1109,366 1109,568" fill="none" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>

            <!-- 9. Notificación de OC / OS u Contrato (Carril 4) -> Verificación condiciones contractuales (Carril 1) -->
            <polyline points="1152,704 1177,704 1177,108" fill="none" stroke="#0F172A" stroke-width="1.4" marker-end="url(#arrowHead)"/>
          </svg>
        </div>
      </div>

      <!-- Tarjetas de Puntos Clave de Control y Trazabilidad del Flujo 8 UIT -->
      <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <div class="flex items-center gap-2.5">
            <span class="w-8 h-8 rounded-lg bg-blue-100 text-blue-700 font-display font-bold text-sm flex items-center justify-center">01</span>
            <h3 class="font-display font-bold text-navy-900 text-base">Filtro de Conformidad y CMN</h3>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            Logística valida si las <strong>EETT/TDR</strong> cumplen requisitos técnicos y están en el <strong>Cuadro Multianual de Necesidades (CMN)</strong>; de no ser así, se devuelve al Área Usuaria para subsanación trazable.
          </p>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <div class="flex items-center gap-2.5">
            <span class="w-8 h-8 rounded-lg bg-teal-100 text-teal-700 font-display font-bold text-sm flex items-center justify-center">02</span>
            <h3 class="font-display font-bold text-navy-900 text-base">Candado Presupuestal (CCP)</h3>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            Tras determinar la cuantía en el cuadro comparativo, la GAF solicita disponibilidad a <strong>Presupuesto</strong>, quien emite la <strong>Certificación y Previsión Presupuestal</strong> antes de autorizar el gasto.
          </p>
        </div>

        <div class="bg-white rounded-2xl p-5 border border-slate-200 shadow-sm space-y-2">
          <div class="flex items-center gap-2.5">
            <span class="w-8 h-8 rounded-lg bg-indigo-100 text-indigo-700 font-display font-bold text-sm flex items-center justify-center">03</span>
            <h3 class="font-display font-bold text-navy-900 text-base">Cierre y Conformidad Usuaria</h3>
          </div>
          <p class="text-xs sm:text-sm text-slate-600 leading-relaxed">
            Emitida y notificada la <strong>Orden de Compra/Servicio (OC/OS) o Contrato</strong>, el proceso retorna al <strong>Área Usuaria</strong> para verificar condiciones contractuales y dar conformidad de cierre.
          </p>
        </div>
      </div>
    </section>

    <!-- ============================================================================
         MÓDULO 7: APLICACIÓN WEB — PROTOTIPO FUNCIONAL SIGA - FLUJO 8 UIT
         ============================================================================ -->
    <section id="slide-7" class="slide-panel hidden space-y-6">
      <!-- Launchpad Principal de Demostración en Vivo -->
      <div class="relative overflow-hidden rounded-3xl bg-gradient-to-br from-navy-900 via-blue-950 to-slate-900 text-white p-6 sm:p-10 shadow-xl border border-blue-800/50">
        <div class="absolute -right-24 -top-24 w-96 h-96 rounded-full bg-blue-500/15 blur-3xl pointer-events-none"></div>
        <div class="absolute -left-24 -bottom-24 w-96 h-96 rounded-full bg-emerald-500/15 blur-3xl pointer-events-none"></div>

        <div class="relative z-10 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
          <!-- Columna Izquierda: Presentación de la Solución -->
          <div class="lg:col-span-7 space-y-5">
            <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-emerald-500/20 border border-emerald-400/30 text-xs font-bold text-emerald-300">
              <span class="w-2 h-2 rounded-full bg-emerald-400 animate-pulse"></span>
              <span>PUNTO 07 • PROTOTIPO FUNCIONAL EN VIVO</span>
            </div>

            <h2 class="font-display font-extrabold text-2xl sm:text-4xl leading-tight">
              Aplicación Web: SIGA — Flujo ≤ 8 UIT (Gestión y Trazabilidad Municipal)
            </h2>

            <p class="text-slate-200 text-sm sm:text-base leading-relaxed">
              Solución digital diseñada para automatizar de extremo a extremo el diagrama de flujo inter-orgánico presentado en el Punto 6, eliminando expedientes físicos en papel y brindando trazabilidad en tiempo real a las 5 áreas municipales involucradas.
            </p>

            <!-- Caja de URL y Botones de Acción -->
            <div class="p-4 rounded-2xl bg-white/10 border border-white/15 backdrop-blur-xs space-y-3">
              <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 bg-navy-900/90 px-3.5 py-2.5 rounded-xl border border-white/10">
                <code id="sigaAppUrlText" class="text-xs sm:text-sm text-teal-300 font-mono break-all">
                  https://siga-flujo-8-uit-gesti-n-y-trazabilidad-municipal.ai.studio/
                </code>
                <button type="button" onclick="copyAppUrl()"
                  class="shrink-0 px-3 py-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-white text-xs font-semibold transition flex items-center gap-1.5">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z"/>
                  </svg>
                  <span id="copyUrlBtnText">Copiar enlace</span>
                </button>
              </div>

              <div class="flex flex-wrap items-center gap-3 pt-1">
                <a href="https://siga-flujo-8-uit-gesti-n-y-trazabilidad-municipal.ai.studio/"
                   target="_blank"
                   rel="noopener noreferrer"
                   class="px-6 py-3.5 rounded-xl bg-emerald-500 hover:bg-emerald-400 text-navy-900 font-display font-extrabold text-sm sm:text-base shadow-lg shadow-emerald-950/40 transition flex items-center gap-2.5">
                  <span>Abrir Aplicación Web SIGA - Flujo 8 UIT</span>
                  <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="M10 6H6a2 2 0 00-2 2v10a2 2 0 002 2h10a2 2 0 002-2v-4M14 4h6m0 0v6m0-6L10 14"/>
                  </svg>
                </a>

                <button type="button" onclick="goToSlide(6)"
                  class="px-4 py-3 rounded-xl bg-white/10 hover:bg-white/20 text-white text-xs sm:text-sm font-semibold border border-white/15 transition">
                  ← Revisar Diagrama de Flujo (Punto 6)
                </button>
              </div>
            </div>
          </div>

          <!-- Columna Derecha: Vista Previa Descriptiva de Módulos de la App -->
          <div class="lg:col-span-5 bg-white/5 border border-white/15 rounded-2xl p-5 sm:p-6 space-y-4">
            <div class="flex items-center justify-between border-b border-white/10 pb-3">
              <span class="font-display font-bold text-sm text-amber-300 uppercase tracking-wider">Arquitectura Funcional del Prototipo</span>
              <span class="px-2.5 py-0.5 rounded-full bg-blue-500/20 text-blue-200 text-xs font-bold">5 Roles BPMN</span>
            </div>

            <ul class="space-y-3 text-xs sm:text-sm text-slate-200">
              <li class="flex items-start gap-3 bg-white/5 p-3 rounded-xl border border-white/10">
                <span class="w-6 h-6 rounded-lg bg-blue-500 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">1</span>
                <div>
                  <strong class="text-white block">Bandejas por Unidad Orgánica</strong>
                  Interfaz diferenciada para Área Usuaria, Gerencia Municipal, GAF, Logística y Presupuesto.
                </div>
              </li>
              <li class="flex items-start gap-3 bg-white/5 p-3 rounded-xl border border-white/10">
                <span class="w-6 h-6 rounded-lg bg-teal-500 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">2</span>
                <div>
                  <strong class="text-white block">Validación CMN y Subsanación Digital</strong>
                  Control de observaciones de EETT/TDR sin traslados físicos de carpetas entre oficinas.
                </div>
              </li>
              <li class="flex items-start gap-3 bg-white/5 p-3 rounded-xl border border-white/10">
                <span class="w-6 h-6 rounded-lg bg-indigo-500 text-white font-bold text-xs flex items-center justify-center shrink-0 mt-0.5">3</span>
                <div>
                  <strong class="text-white block">Trazabilidad de Certificación y OC/OS</strong>
                  Registro auditado desde el cuadro comparativo hasta la certificación presupuestal y conformidad final.
                </div>
              </li>
            </ul>
          </div>
        </div>
      </div>

      <!-- Conexión Directa con el Diagnóstico y Propuestas de los PGD -->
      <div class="bg-white rounded-2xl p-6 border border-slate-200 shadow-sm space-y-4">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 border-b border-slate-100 pb-3">
          <h3 class="font-display font-bold text-lg text-navy-900">Alineamiento Estratégico con los Planes de Gobierno Digital (PGD)</h3>
          <span class="text-xs font-semibold text-slate-500">Cierre de brechas identificadas en Colán, Tambogrande y Castilla</span>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-4 text-sm">
          <div class="p-4 rounded-xl bg-colan-light/50 border border-colan-border">
            <span class="text-xs font-bold uppercase text-colan block mb-1">Impacto en M.D. Colán</span>
            <p class="text-slate-700 text-xs sm:text-sm leading-relaxed">
              Supera la <strong>cultura orientada al papel</strong> y la falta de interoperabilidad en almacén y logística mediante un flujo electrónico estandarizado.
            </p>
          </div>
          <div class="p-4 rounded-xl bg-tambo-light/50 border border-tambo-border">
            <span class="text-xs font-bold uppercase text-tambo block mb-1">Impacto en M.D. Tambogrande</span>
            <p class="text-slate-700 text-xs sm:text-sm leading-relaxed">
              Complementa sus desarrollos propios digitalizando el <strong>proceso interno de contratación ≤ 8 UIT</strong> y consolidando el Modelo de Gestión Documental (MGD).
            </p>
          </div>
          <div class="p-4 rounded-xl bg-castilla-light/50 border border-castilla-border">
            <span class="text-xs font-bold uppercase text-castilla block mb-1">Impacto en M.D. Castilla</span>
            <p class="text-slate-700 text-xs sm:text-sm leading-relaxed">
              Articula la trazabilidad previa de requerimientos con su ecosistema operativo de <strong>SIGA MEF y SIAF-SP</strong> (90.02% ejecución Meta 0057).
            </p>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- ==================== MODAL PANTALLA COMPLETA PARA DIAGRAMA DE FLUJO (PUNTO 6) ==================== -->
  <div id="diagramModal" class="fixed inset-0 z-50 hidden bg-slate-950/85 backdrop-blur-xs flex items-center justify-center p-3 sm:p-6" role="dialog" aria-modal="true" aria-labelledby="diagramModalTitle">
    <div class="bg-white rounded-2xl w-full max-w-[1440px] max-h-[94vh] flex flex-col shadow-2xl overflow-hidden">
      <div class="bg-navy-900 text-white px-5 py-3.5 flex items-center justify-between">
        <div>
          <span class="text-[11px] font-bold uppercase tracking-wider text-teal-300">Vista Ampliada para Exposición</span>
          <h3 id="diagramModalTitle" class="font-display font-bold text-base sm:text-lg">
            Diagrama de Flujo Funcional: Proceso de Requerimiento ≤ 8 UIT
          </h3>
        </div>
        <button type="button" onclick="closeDiagramModal()"
          class="px-3.5 py-1.5 rounded-xl bg-white/15 hover:bg-rose-600 text-white text-xs font-bold transition flex items-center gap-1.5">
          <span>Cerrar (ESC)</span>
        </button>
      </div>
      <div id="diagramModalBody" class="p-4 overflow-auto flex-1 bg-slate-50 flex items-start justify-center">
        <!-- Se clona el SVG nítido al abrir -->
      </div>
    </div>
  </div>

  <!-- ==================== FOOTER ACADÉMICO ==================== -->
  <footer class="bg-white border-t border-slate-200 py-4 px-4 sm:px-6 lg:px-8 text-xs text-slate-500">
    <div class="max-w-[1440px] mx-auto flex flex-col sm:flex-row items-center justify-between gap-2">
      <span>Curso de Posgrado: <strong class="text-navy-900">Sistemas de Aplicación Gerencial aplicado a la Gestión Pública</strong></span>
      <span>Fuente: Comparativo PGD (Colán, Tambogrande, Castilla) + Flujo ≤ 8 UIT & Prototipo SIGA • Usa ← / → para navegar</span>
    </div>
  </footer>

  <!-- ==================== JAVASCRIPT DE NAVEGACIÓN, GRÁFICOS, DIAGRAMA Y FILTROS ==================== -->
  <script>
    // Estado global de la presentación (Inicio + Puntos 1 al 7 = 8 láminas)
    let currentSlide = 0;
    const totalSlides = 8;
    let currentFilter = 'all';
    let computersChartInstance = null;
    let serversPrintersChartInstance = null;
    let diagramZoom = 1;

    // Inicialización al cargar la página
    window.addEventListener('DOMContentLoaded', () => {
      updateSlideUI();
    });

    // Cambiar de diapositiva/módulo
    function goToSlide(index) {
      if (index < 0 || index >= totalSlides) return;
      currentSlide = index;

      // Mostrar solo la sección activa
      for (let i = 0; i < totalSlides; i++) {
        const panel = document.getElementById(`slide-${i}`);
        if (panel) {
          if (i === currentSlide) {
            panel.classList.remove('hidden');
          } else {
            panel.classList.add('hidden');
          }
        }
      }

      updateSlideUI();

      // Si entramos al Módulo 1 (Hardware), renderizar/redimensionar gráficos Chart.js
      if (currentSlide === 1) {
        setTimeout(() => {
          renderHardwareCharts();
        }, 40);
      }

      window.scrollTo({ top: 0, behavior: 'smooth' });
    }

    function nextSlide() {
      if (currentSlide < totalSlides - 1) {
        goToSlide(currentSlide + 1);
      }
    }

    function prevSlide() {
      if (currentSlide > 0) {
        goToSlide(currentSlide - 1);
      }
    }

    // Actualizar botones de barra superior y pestañas
    function updateSlideUI() {
      const counter = document.getElementById('slideCounter');
      const btnPrev = document.getElementById('btnPrev');
      const btnNext = document.getElementById('btnNext');

      if (counter) counter.textContent = `${currentSlide + 1} / ${totalSlides}`;
      if (btnPrev) btnPrev.disabled = currentSlide === 0;
      if (btnNext) btnNext.disabled = currentSlide === totalSlides - 1;

      const tabs = document.querySelectorAll('.slide-tab');
      tabs.forEach((tab) => {
        const idx = Number(tab.getAttribute('data-slide-tab'));
        if (idx === currentSlide) {
          tab.className = 'slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-semibold transition-all bg-teal-600 text-white shadow';
        } else {
          tab.className = 'slide-tab shrink-0 px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-slate-300 hover:text-white hover:bg-white/10 transition-all';
        }
      });
    }

    // Soporte de teclado (Flechas Izquierda / Derecha y ESC para modal)
    document.addEventListener('keydown', (e) => {
      if (e.key === 'Escape') {
        closeDiagramModal();
        return;
      }
      if (['INPUT', 'TEXTAREA', 'SELECT'].includes(document.activeElement.tagName)) return;
      if (e.key === 'ArrowRight') {
        nextSlide();
      } else if (e.key === 'ArrowLeft') {
        prevSlide();
      }
    });

    // ==================== CONTROLES DEL DIAGRAMA DE FLUJO (PUNTO 6) ====================
    function adjustDiagramZoom(delta) {
      diagramZoom = Math.min(1.75, Math.max(0.7, Number((diagramZoom + delta).toFixed(2))));
      applyDiagramZoom();
    }

    function resetDiagramZoom() {
      diagramZoom = 1;
      applyDiagramZoom();
    }

    function applyDiagramZoom() {
      const wrapper = document.getElementById('bpmnZoomWrapper');
      const label = document.getElementById('diagramZoomLabel');
      if (wrapper) {
        wrapper.style.transform = `scale(${diagramZoom})`;
        wrapper.style.width = `${diagramZoom * 100}%`;
      }
      if (label) {
        label.textContent = `${Math.round(diagramZoom * 100)}%`;
      }
    }

    function setDiagramLaneFocus(lane) {
      const svg = document.getElementById('bpmnViewport');
      if (svg) {
        svg.setAttribute('data-lane-focus', lane);
      }
      const buttons = document.querySelectorAll('.lane-btn');
      buttons.forEach((btn) => {
        if (btn.getAttribute('data-lane-btn') === lane) {
          btn.className = 'lane-btn px-3 py-1.5 rounded-lg font-bold bg-navy-900 text-white shadow-xs transition';
        } else {
          btn.className = 'lane-btn px-3 py-1.5 rounded-lg font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
        }
      });
    }

    function openDiagramModal() {
      const modal = document.getElementById('diagramModal');
      const body = document.getElementById('diagramModalBody');
      const svg = document.getElementById('bpmnViewport');
      if (!modal || !body || !svg) return;

      body.innerHTML = '';
      const cloned = svg.cloneNode(true);
      cloned.removeAttribute('id');
      cloned.style.minWidth = '1120px';
      cloned.style.width = '100%';
      body.appendChild(cloned);
      modal.classList.remove('hidden');
    }

    function closeDiagramModal() {
      const modal = document.getElementById('diagramModal');
      if (modal) modal.classList.add('hidden');
    }

    // ==================== COPIAR ENLACE DE APLICACIÓN WEB (PUNTO 7) ====================
    function copyAppUrl() {
      const url = 'https://siga-flujo-8-uit-gesti-n-y-trazabilidad-municipal.ai.studio/';
      const btnText = document.getElementById('copyUrlBtnText');
      try {
        const tempInput = document.createElement('input');
        tempInput.value = url;
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand('copy');
        document.body.removeChild(tempInput);
        if (btnText) {
          btnText.textContent = '¡Enlace copiado!';
          setTimeout(() => {
            btnText.textContent = 'Copiar enlace';
          }, 2200);
        }
      } catch (err) {
        console.warn('No se pudo copiar el enlace:', err);
      }
    }

    // Filtro Global de Municipalidad
    function setGlobalFilter(muni) {
      currentFilter = muni;
      document.body.setAttribute('data-filter', muni);

      const buttons = document.querySelectorAll('.filter-btn');
      buttons.forEach((btn) => {
        const target = btn.getAttribute('data-filter-btn');
        if (target === muni) {
          btn.classList.add('bg-white', 'text-navy-900', 'shadow-sm');
          btn.classList.remove('text-blue-200', 'text-teal-200', 'text-indigo-200');
        } else {
          btn.classList.remove('bg-white', 'text-navy-900', 'shadow-sm');
          if (target === 'colan') btn.classList.add('text-blue-200');
          if (target === 'tambogrande') btn.classList.add('text-teal-200');
          if (target === 'castilla') btn.classList.add('text-indigo-200');
        }
      });
    }

    // Acción rápida desde tarjetas de inicio
    function focusAndGo(muni, slideIdx) {
      setGlobalFilter(muni);
      goToSlide(slideIdx);
    }

    // Alternar Pantalla Completa
    function toggleFullscreen() {
      try {
        if (!document.fullscreenElement) {
          document.documentElement.requestFullscreen();
        } else if (document.exitFullscreen) {
          document.exitFullscreen();
        }
      } catch (err) {
        console.warn('Pantalla completa no disponible en este contenedor:', err);
      }
    }

    // Alternar vista de Hardware (Tarjetas vs Matriz)
    function setHwView(mode) {
      const cards = document.getElementById('hwCardsContainer');
      const table = document.getElementById('hwTableContainer');
      const btnCards = document.getElementById('hwViewCardsBtn');
      const btnTable = document.getElementById('hwViewTableBtn');

      if (mode === 'cards') {
        cards.classList.remove('hidden');
        table.classList.add('hidden');
        btnCards.className = 'px-3.5 py-2 rounded-xl text-xs font-bold bg-navy-900 text-white shadow-sm transition';
        btnTable.className = 'px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
      } else {
        cards.classList.add('hidden');
        table.classList.remove('hidden');
        btnTable.className = 'px-3.5 py-2 rounded-xl text-xs font-bold bg-navy-900 text-white shadow-sm transition';
        btnCards.className = 'px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
      }
    }

    // Filtrar Capas de Software
    function filterSoftwareLayer(layer) {
      const blocks = document.querySelectorAll('[data-sw-layer]');
      blocks.forEach((el) => {
        if (layer === 'all' || el.getAttribute('data-sw-layer') === layer) {
          el.classList.remove('hidden');
        } else {
          el.classList.add('hidden');
        }
      });

      const tabs = document.querySelectorAll('.sw-tab');
      tabs.forEach((t) => {
        if (t.getAttribute('data-sw-tab') === layer) {
          t.className = 'sw-tab px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-navy-900 text-white shadow-sm transition';
        } else {
          t.className = 'sw-tab px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold bg-slate-100 text-slate-700 hover:bg-slate-200 transition';
        }
      });
    }

    // Alternar Pestaña FODA (Tecnológico vs Administrativo)
    function setFodaTab(tab) {
      const techPanel = document.getElementById('fodaTechPanel');
      const adminPanel = document.getElementById('fodaAdminPanel');
      const techBtn = document.getElementById('fodaTabTechBtn');
      const adminBtn = document.getElementById('fodaTabAdminBtn');

      if (tab === 'tech') {
        techPanel.classList.remove('hidden');
        adminPanel.classList.add('hidden');
        techBtn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-navy-900 text-white shadow transition';
        adminBtn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold text-slate-700 hover:bg-white/80 transition';
      } else {
        techPanel.classList.add('hidden');
        adminPanel.classList.remove('hidden');
        adminBtn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-bold bg-navy-900 text-white shadow transition';
        techBtn.className = 'px-4 py-2 rounded-xl text-xs sm:text-sm font-semibold text-slate-700 hover:bg-white/80 transition';
      }
    }

    // Renderizar Gráficos Chart.js en Módulo 1
    function renderHardwareCharts() {
      const ctx1 = document.getElementById('chartComputers');
      const ctx2 = document.getElementById('chartServersPrinters');
      if (!ctx1 || !ctx2 || typeof Chart === 'undefined') return;

      if (computersChartInstance) {
        computersChartInstance.destroy();
      }
      if (serversPrintersChartInstance) {
        serversPrintersChartInstance.destroy();
      }

      // Gráfico 1: PCs de Escritorio vs Laptops
      computersChartInstance = new Chart(ctx1, {
        type: 'bar',
        data: {
          labels: ['M.D. de Colán (62)', 'M.D. de Tambogrande (244)', 'M.D. de Castilla (292)'],
          datasets: [
            {
              label: 'PCs de Escritorio',
              data: [48, 220, 268],
              backgroundColor: ['#2563EB', '#0D9488', '#4F46E5'],
              borderRadius: 8,
            },
            {
              label: 'Laptops / Portátiles',
              data: [14, 24, 24],
              backgroundColor: ['#93C5FD', '#5EEAD4', '#A5B4FC'],
              borderRadius: 8,
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: 'bottom',
              labels: { font: { family: 'Inter', weight: '600', size: 12 } }
            },
            tooltip: {
              backgroundColor: '#0F2942',
              padding: 10,
              cornerRadius: 8
            }
          },
          scales: {
            y: {
              beginAtZero: true,
              grid: { color: '#E2E8F0' },
              ticks: { font: { family: 'Inter', size: 11 } }
            },
            x: {
              grid: { display: false },
              ticks: { font: { family: 'Plus Jakarta Sans', weight: '700', size: 12 } }
            }
          }
        }
      });

      // Gráfico 2: Servidores e Impresoras (Eje Dual)
      serversPrintersChartInstance = new Chart(ctx2, {
        type: 'bar',
        data: {
          labels: ['M.D. de Colán', 'M.D. de Tambogrande', 'M.D. de Castilla'],
          datasets: [
            {
              label: 'Servidores Físicos (Eje Izq.)',
              data: [2, 3, 7],
              backgroundColor: '#0F2942',
              borderRadius: 8,
              yAxisID: 'yServers',
            },
            {
              label: 'Impresoras (Eje Der.)',
              data: [46, 112, 88],
              backgroundColor: '#D97706',
              borderRadius: 8,
              yAxisID: 'yPrinters',
            }
          ]
        },
        options: {
          responsive: true,
          maintainAspectRatio: false,
          plugins: {
            legend: {
              position: 'bottom',
              labels: { font: { family: 'Inter', weight: '600', size: 12 } }
            },
            tooltip: {
              backgroundColor: '#0F2942',
              padding: 10,
              cornerRadius: 8
            }
          },
          scales: {
            yServers: {
              type: 'linear',
              position: 'left',
              beginAtZero: true,
              suggestedMax: 10,
              title: { display: true, text: 'Servidores', font: { weight: 'bold', size: 11 } },
              grid: { color: '#E2E8F0' }
            },
            yPrinters: {
              type: 'linear',
              position: 'right',
              beginAtZero: true,
              suggestedMax: 130,
              title: { display: true, text: 'Impresoras', font: { weight: 'bold', size: 11 } },
              grid: { drawOnChartArea: false }
            },
            x: {
              grid: { display: false },
              ticks: { font: { family: 'Plus Jakarta Sans', weight: '700', size: 12 } }
            }
          }
        }
      });
    }
  </script>
</body>
</html>
