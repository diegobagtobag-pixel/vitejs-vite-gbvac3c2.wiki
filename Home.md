<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Gestión de Almacén Die Colaborativa (WMS y Dashboard Operacional)</title>
    <!-- Carga de Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com/"></script>
    <!-- Carga de Chart.js para gráficos dinámicos -->
    <script src="https://cdn.jsdelivr.net/npm/chart.js@3.7.1/dist/chart.min.js"></script>
   
    <!-- Configuración y Estilos Neumórficos -->
    <script>
        // Configuración de colores Neumórficos para uso en clases de Tailwind
        tailwind.config = {
            theme: {
                extend: {
                    colors: {
                        'soft-bg': '#E0E5EC',
                        'soft-shadow-dark': '#A3B1C6',
                        'soft-shadow-light': '#FFFFFF',
                        'accent-blue': '#3B82F6', // Blue-500
                        'accent-purple': '#9333ea', // Violet-600
                    },
                    boxShadow: {
                        // Sombra convexa (levantada) para tarjetas
                        'neumorphic': '6px 6px 12px #A3B1C6, -6px -6px 12px #FFFFFF',
                        // Sombra cóncava (presionada) para inputs y activos
                        'neumorphic-inner': 'inset 3px 3px 6px #A3B1C6, inset -3px -3px 6px #FFFFFF',
                    }
                }
            }
        }
    </script>

    <style>
        /* Base: Fondo de la pantalla y la fuente */
        body {
            font-family: 'Inter', sans-serif;
            background-color: #E0E5EC; /* soft-bg */
        }
       
        /* Contenedor Principal (Simulando la base del hardware) */
        .main-container {
            background-color: #E0E5EC;
            box-shadow: 10px 10px 20px #94A1B2, -10px -10px 20px #FFFFFF; /* Borde más pronunciado */
            min-height: 98vh;
        }

        /* Tarjeta Neumórfica (Convexa) */
        .card {
            box-shadow: 6px 6px 12px #A3B1C6, -6px -6px 12px #FFFFFF;
            transition: all 0.3s ease;
            border-radius: 1rem;
            background-color: #E0E5EC;
        }
        .card:hover {
            box-shadow: 4px 4px 8px #A3B1C6, -4px -4px 8px #FFFFFF; /* Efecto de 'pop' sutil */
            transform: translateY(-1px);
        }

        /* Botones y Tabs (Base Neumórfica) */
        .neumorphic-control {
            background-color: #E0E5EC;
            box-shadow: 4px 4px 8px #A3B1C6, -4px -4px 8px #FFFFFF;
            transition: all 0.2s;
        }
        .neumorphic-control:hover {
            box-shadow: 2px 2px 5px #A3B1C6, -2px -2px 5px #FFFFFF;
        }
        .neumorphic-control:active {
            box-shadow: inset 3px 3px 6px #A3B1C6, inset -3px -3px 6px #FFFFFF; /* Presionado */
        }

        /* Tabs de Navegación */
        .tab-button {
            transition: all 0.3s ease;
            font-weight: 600;
            border-bottom: 3px solid transparent;
            /* Estilo base de botón neumórfico */
            @apply px-4 py-3 text-sm text-gray-600 neumorphic-control rounded-lg m-1;
        }
        .tab-button.active {
            /* Estilo activo: Presionado (cóncavo) */
            color: #1d4ed8; /* blue-700 */
            border-bottom: none; /* Eliminar el borde antiguo */
            box-shadow: inset 3px 3px 6px #A3B1C6, inset -3px -3px 6px #FFFFFF;
            background-color: #D1D9E6; /* Tono ligeramente más oscuro */
        }

        /* Contenedor de Gráficos (Para que se vean 'hundidos' en el fondo) */
        .chart-container-inner {
            background-color: #E0E5EC;
            box-shadow: inset 5px 5px 10px #A3B1C6, inset -5px -5px 10px #FFFFFF;
            border-radius: 0.75rem;
            padding: 1rem;
        }
        .chart-container {
            height: 280px;
            max-width: 100%;
            margin: 0 auto;
            padding: 0; /* padding se moverá al .chart-container-inner */
        }
       
        /* Inputs y Selects (Estilo Cóncavo/Presionado) */
        .control-input {
            border: none; /* Eliminar borde físico */
            padding: 10px;
            border-radius: 8px;
            width: 100%;
            background-color: #E0E5EC;
            box-shadow: inset 2px 2px 5px #A3B1C6, inset -2px -2px 5px #FFFFFF; /* Cóncavo por defecto */
            transition: all 0.2s;
            color: #1f2937; /* Color de texto oscuro */
        }
        .control-input:focus {
            /* Mantener un foco sutil sin bordes fuertes */
            outline: none;
            box-shadow: inset 1px 1px 2px #A3B1C6, inset -1px -1px 2px #FFFFFF, 0 0 0 3px rgba(59, 130, 246, 0.3);
        }

        /* Títulos de Flujo */
        .flow-title {
            font-size: 1.5rem;
            font-weight: 700;
            color: #1e3a8a; /* blue-900 */
            margin-bottom: 1rem;
            padding-bottom: 0.5rem;
            /* Eliminar borde y usar un texto/sombra más suave */
            border-bottom: none;
            text-shadow: 1px 1px 1px #FFFFFF;
        }

        .metric-value {
            font-size: 2.25rem;
            font-weight: 800;
            text-shadow: 1px 1px 2px #D1D9E6; /* Sombra sutil */
        }

        /* Estilo para mensajes emergentes */
        #data-control-message.success, #data-control-message.error {
             /* Aplicar un estilo de card para el mensaje */
            box-shadow: 4px 4px 8px #A3B1C6, -4px -4px 8px #FFFFFF;
        }
        #data-control-message.success {
            background-color: #d1fae5;
            color: #065f46;
        }
        #data-control-message.error {
            background-color: #fee2e2;
            color: #991b1b;
        }
        /* Estilo para botones principales de acción (coloreados y neumórficos) */
        .action-button-purple {
            @apply neumorphic-control bg-purple-600 text-white rounded-lg font-bold;
            box-shadow: 6px 6px 12px #9333ea55, -6px -6px 12px #FFFFFF; /* Sombra de color */
        }
        .action-button-purple:hover {
            @apply bg-purple-700;
            box-shadow: 4px 4px 8px #9333ea77, -4px -4px 8px #FFFFFF;
        }
        .action-button-yellow {
            @apply neumorphic-control bg-yellow-600 text-white rounded-lg font-bold;
            box-shadow: 6px 6px 12px #ca8a0455, -6px -6px 12px #FFFFFF;
        }
        .action-button-yellow:hover {
            @apply bg-yellow-700;
            box-shadow: 4px 4px 8px #ca8a0477, -4px -4px 8px #FFFFFF;
        }
        .action-button-cyan {
            @apply neumorphic-control bg-cyan-600 text-white rounded-lg font-bold;
            box-shadow: 6px 6px 12px #06b6d455, -6px -6px 12px #FFFFFF;
        }
        .action-button-cyan:hover {
            @apply bg-cyan-700;
            box-shadow: 4px 4px 8px #06b6d477, -4px -4px 8px #FFFFFF;
        }
        .action-button-green {
            @apply neumorphic-control bg-green-600 text-white rounded-lg font-bold;
            box-shadow: 6px 6px 12px #16a34a55, -6px -6px 12px #FFFFFF;
        }
        .action-button-green:hover {
            @apply bg-green-700;
            box-shadow: 4px 4px 8px #16a34a77, -4px -4px 8px #FFFFFF;
        }
        .action-button-red {
            @apply neumorphic-control bg-red-600 text-white rounded-lg font-bold;
            box-shadow: 6px 6px 12px #dc262655, -6px -6px 12px #FFFFFF;
        }
        .action-button-red:hover {
            @apply bg-red-700;
            box-shadow: 4px 4px 8px #dc262677, -4px -4px 8px #FFFFFF;
        }
    </style>
</head>
<body class="p-0 sm:p-4">

    <!-- Overlay de Carga -->
    <div id="loading-overlay" class="fixed inset-0 neumorphic-bg flex items-center justify-center z-[2000] text-xl font-bold text-gray-700 opacity-90">
        Cargando Sistema de Gestión de Almacén DIE (Modo Colaborativo)...
    </div>

    <!-- Contenedor Principal (Neumórfico) -->
    <div class="max-w-7xl mx-auto main-container rounded-xl overflow-hidden min-h-screen">
       
        <!-- Header: Mantenemos el color fuerte para contraste -->
        <header class="bg-blue-800 text-white p-6">
            <h1 class="text-3xl font-extrabold">GESTIÓN DE ALMACÉN DIE - COLABORATIVO</h1>
            <p class="text-blue-300 mt-1 text-sm">
                <span id="auth-status">Conectando...</span> | ID Usuario: <span id="user-id-display" class="font-mono">N/A</span>
            </p>
        </header>

        <!-- Navegación por Pestañas (Neumórfico Suave) -->
        <div class="flex border-b-2 border-soft-shadow-dark/30 bg-soft-bg overflow-x-auto p-2">
            <!-- NOTA: Las clases 'tab-button' ya tienen el estilo neumórfico definido en el CSS -->
            <button class="tab-button px-4 py-3 text-sm text-gray-600" onclick="openTab('dashboard')">Dashboard Supervisor</button>
            <button class="tab-button active px-4 py-3 text-sm text-gray-600" onclick="openTab('data-management')">Gestión WMS: Flujo Completo</button>
        </div>

        <!-- Contenido de las Pestañas -->
        <div id="content-container" class="p-4 sm:p-6 bg-soft-bg">
           
            <!-- Pestaña 1: Dashboard Supervisor (Monitoreo con Gráficos) -->
            <div id="dashboard" class="tab-content hidden">
                <h2 class="text-3xl font-bold mb-6 text-blue-700 text-shadow-lg">Dashboard de Monitoreo en Tiempo Real</h2>
                <p class="mb-6 text-gray-700">Visualización dinámica y colaborativa de Indicadores Clave (KPIs) e Inventario.</p>

                <!-- 1. GRÁFICOS INNOVADORES -->
                <div class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-8">
                   
                    <!-- Gráfico ITR: Composición de Inventario -->
                    <div class="card p-5 rounded-xl border-t-4 border-green-500">
                        <h3 class="font-bold text-lg mb-2 text-green-700">Composición de Inventario (ITR)</h3>
                        <div class="chart-container-inner">
                            <div class="chart-container">
                                <canvas id="inventory-chart"></canvas>
                            </div>
                            <p class="text-center text-xs text-gray-500">Distribución de SKU por tipo de material.</p>
                        </div>
                    </div>

                    <!-- Gráfico LMS: Carga de Tareas -->
                    <div class="card p-5 rounded-xl border-t-4 border-blue-500">
                        <h3 class="font-bold text-lg mb-2 text-blue-700">Carga de Trabajo (LMS)</h3>
                        <div class="chart-container-inner">
                            <div class="chart-container">
                                <canvas id="tasks-chart"></canvas>
                            </div>
                            <p class="text-center text-xs text-gray-500">Tareas activas pendientes por tipo.</p>
                        </div>
                    </div>

                    <!-- Gráfico OUTFLOW: Desperdicios Total -->
                    <div class="card p-5 rounded-xl border-t-4 border-red-600 relative">
                        <h3 class="font-bold text-lg mb-2 text-red-700">Salida de Desperdicios (KPI)</h3>
                        <div class="chart-container-inner flex items-center justify-center">
                            <div class="chart-container">
                                 <canvas id="waste-chart"></canvas>
                            </div>
                        </div>
                        <p class="text-center text-xs text-gray-500 mt-2">Objetivo Anual: <span id="waste-target">5000 Kg</span></p>
                    </div>
                </div>

                <!-- 2. MÉTRICAS CLAVE y SALIDA DE DESPERDICIOS -->
                <div class="grid grid-cols-2 md:grid-cols-4 gap-6 mb-8">
                    <!-- Las tarjetas ya usan la clase .card -->
                    <div class="card p-5 rounded-xl border-b-4 border-yellow-600">
                        <p class="text-xs font-semibold text-gray-500">Tasa de Picking (Unid/H)</p>
                        <div id="picking-rate" class="metric-value text-yellow-600 mt-1">0</div>
                    </div>
                    <div class="card p-5 rounded-xl border-b-4 border-blue-500">
                        <p class="text-xs font-semibold text-gray-500">Ahorro por Interleaving</p>
                        <div id="interleaving-savings" class="metric-value text-blue-600 mt-1">0%</div>
                    </div>
                    <div class="card p-5 rounded-xl border-b-4 border-red-600">
                        <p class="text-xs font-semibold text-gray-500">Total Bultos Desperdicio</p>
                        <div id="total-waste-bultos" class="metric-value text-red-700 mt-1">0</div>
                    </div>
                    <div class="card p-5 rounded-xl border-b-4 border-gray-500">
                        <p class="text-xs font-semibold text-gray-500">Peso Total Desperdicio (Kg)</p>
                        <div id="total-waste-weight" class="metric-value text-gray-700 mt-1">0.00</div>
                    </div>
                </div>


                <!-- 3. Listas de Datos Operacionales (ITR, LMS, Flow) -->
                <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
                    <div>
                        <h3 class="text-xl font-bold mb-3 text-gray-800 border-b pb-2">Inventario en Ubicación (ITR) (<span id="inv-count">0</span> SKUs)</h3>
                        <!-- Aplicamos estilo de 'card' a la lista -->
                        <div id="inventory-list" class="card p-4 rounded-lg max-h-80 overflow-y-auto">
                            Cargando inventario...
                        </div>
                    </div>
                    <div>
                        <h3 class="text-xl font-bold mb-3 text-gray-800 border-b pb-2">Tareas Activas de Surtido (LMS) (<span id="task-count">0</span> Tareas)</h3>
                        <!-- Aplicamos estilo de 'card' a la lista -->
                        <div id="active-tasks-list" class="card p-4 rounded-lg max-h-80 overflow-y-auto">
                            Cargando tareas activas...
                        </div>
                    </div>
                </div>

                <div class="mt-6">
                    <h3 class="text-xl font-bold mb-3 text-gray-800 border-b pb-2">Registros de Embarque (FLOW) (<span id="shipment-count">0</span> Registros)</h3>
                    <!-- Aplicamos estilo de 'card' a la lista -->
                    <div id="shipments-list" class="card p-4 rounded-lg max-h-64 overflow-y-auto">
                        Cargando registros de embarque...
                    </div>
                </div>
            </div>

            <!-- Pestaña 2: Gestión WMS (Flujo Total) -->
            <div id="data-management" class="tab-content">
                <h2 class="text-3xl font-bold mb-6 text-blue-700">Control WMS: Flujo Completo (Inbound, Storage, Production, Outbound)</h2>
                <p class="mb-6 text-gray-700">Módulos para registrar cada paso de la operación y asegurar la trazabilidad y el inventario. **Los datos son compartidos en tiempo real.**</p>
               
                <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">

                    <!-- COLUMNA 1: INBOUND Y CALIDAD -->
                    <div class="space-y-6">
                        <p class="flow-title border-purple-400">INBOUND & CALIDAD</p>
                        <!-- 1. Módulo I: Recepción de Material (INBOUND) -->
                        <div class="card p-5 rounded-xl border-t-4 border-purple-600">
                            <h3 class="text-xl font-bold mb-4 text-purple-700">1. Recepción de Material</h3>
                            <p class="text-sm text-gray-500 mb-3">Registra la llegada de material (Insumos, Materia Prima).</p>
                            <!-- MANTENIENDO EL ONSUBMIT -->
                            <form id="receiving-form" onsubmit="event.preventDefault(); registerReceiving()">
                                <label class="block mb-2 text-sm font-medium">Orden de Compra (OC ID):</label>
                                <input type="text" id="rec-oc-id" class="control-input mb-3" placeholder="Ej: OC-2024-5012" required>
                                <label class="block mb-2 text-sm font-medium">Material / SKU ID:</label>
                                <input type="text" id="rec-sku-id" class="control-input mb-3" placeholder="Ej: Bobina 98765" required>
                                <label class="block mb-2 text-sm font-medium">Cantidad Recibida:</label>
                                <input type="number" id="rec-qty" class="control-input mb-4" placeholder="100" required>
                                <!-- BOTÓN NEUMÓRFICO DE ACCIÓN -->
                                <button type="submit" class="w-full py-3 action-button-purple transition">Registrar Recepción</button>
                            </form>
                        </div>
                       
                        <!-- 2. Módulo II: Inspección de Calidad (QC) -->
                        <div class="card p-5 rounded-xl border-t-4 border-yellow-500">
                            <h3 class="text-xl font-bold mb-4 text-yellow-700">2. Inspección de Calidad (QC)</h3>
                            <p class="text-sm text-gray-500 mb-3">Asigna el resultado de la inspección de un material.</p>
                            <!-- MANTENIENDO EL ONSUBMIT -->
                            <form id="quality-form" onsubmit="event.preventDefault(); registerQualityCheck()">
                                <label class="block mb-2 text-sm font-medium">SKU / ID de Material:</label>
                                <input type="text" id="qc-material-id" class="control-input mb-3" placeholder="Ej: Bobina 98765" required>
                                <label class="block mb-2 text-sm font-medium">Resultado:</label>
                                <!-- INPUT CON CLASE NEUMÓRFICA -->
                                <select id="qc-result" class="control-input mb-4">
                                    <option value="APROBADO">APROBADO (Pasa a ITR)</option>
                                    <option value="RECHAZADO">RECHAZADO (Cuarentena/Desperdicio)</option>
                                </select>
                                <!-- BOTÓN NEUMÓRFICO DE ACCIÓN -->
                                <button type="submit" class="w-full py-3 action-button-yellow transition">Registrar Resultado de Calidad</button>
                            </form>
                        </div>
                    </div>

                    <!-- COLUMNA 2: PRODUCTION Y STORAGE (MOVIMIENTO DE INVENTARIO) -->
                    <div class="space-y-6">
                        <p class="flow-title border-cyan-400">PRODUCCIÓN & ITR / MOVIMIENTO</p>

                        <!-- 3. Módulo III: REGISTRO DE PRODUCTO TERMINADO (FG) -->
                        <div class="card p-5 rounded-xl border-t-4 border-cyan-600">
                            <h3 class="text-xl font-bold mb-4 text-cyan-700">3. Registro Producto Terminado (FG)</h3>
                            <p class="text-sm text-gray-500 mb-3">Registra el lote de producción para su posterior ubicación.</p>
                            <!-- MANTENIENDO EL ONSUBMIT -->
                            <form id="fg-form" onsubmit="event.preventDefault(); registerFinishedGood()">
                               
                                <label class="block mb-2 text-sm font-medium">SKU / Producto ID:</label>
                                <input type="text" id="fg-sku-id" class="control-input mb-3" placeholder="Ej: PT-LOTE-001" required>

                                <div class="grid grid-cols-2 gap-3 mb-3">
                                    <div>
                                        <label class="block mb-1 text-sm font-medium">Fecha:</label>
                                        <input type="date" id="fg-date" class="control-input" value="${new Date().toISOString().substring(0, 10)}" required>
                                    </div>
                                    <div>
                                        <label class="block mb-1 text-sm font-medium">Turno (Manual):</label>
                                        <!-- CAMBIO: Turno es entrada manual (requisito) -->
                                        <input type="text" id="fg-shift" class="control-input" placeholder="Ej: Turno 1 / Noche" required>
                                    </div>
                                </div>
                               
                                <label class="block mb-2 text-sm font-medium">Máquina de Producción:</label>
                                <input type="text" id="fg-machine" class="control-input mb-3" placeholder="Ej: Extrusora-05" required>

                                <label class="block mb-2 text-sm font-medium">Dimensiones del Producto (mm):</label>
                                <input type="text" id="fg-dimensions" class="control-input mb-3" placeholder="Ej: 500x300x10" required>

                                <label class="block mb-2 text-sm font-medium">Total de Unidades Producidas:</label>
                                <input type="number" id="fg-total" class="control-input mb-3" placeholder="5000" required>
                               
                                <label class="block mb-2 text-sm font-medium">Incidencias (Breve Descripción):</label>
                                <textarea id="fg-incidents" class="control-input mb-4 h-16" placeholder="Ej: 5 unidades con defecto de color." required></textarea>

                                <!-- BOTÓN NEUMÓRFICO DE ACCIÓN -->
                                <button type="submit" class="w-full py-3 action-button-cyan transition">Registrar Producto Terminado</button>
                            </form>
                        </div>

                        <!-- 4. Módulo IV: Gestión de Inventario (ITR) - Asignación (Actualizado y Adaptado) -->
                        <div class="card p-5 rounded-xl border-t-4 border-green-600">
                            <h3 class="text-xl font-bold mb-4 text-green-700">4. Inventario (ITR) - Asignación/Stock</h3>
                            <p class="text-sm text-gray-500 mb-3 font-semibold">Define el tipo de material para los campos específicos.</p>
                            <!-- MANTENIENDO EL ONSUBMIT Y EL ONCHANGE -->
                            <form id="inventory-form" onsubmit="event.preventDefault(); createInventoryRecord()">

                                <label class="block mb-2 text-sm font-medium">Ubicación (ID ÚNICO):</label>
                                <input type="text" id="inv-location" class="control-input mb-3" placeholder="Ej: A01-B05-L02" required>
                               
                                <label class="block mb-2 text-sm font-medium">Tipo Específico de Material:</label>
                                <select id="inv-material-type" class="control-input mb-3" onchange="toggleInventoryFields()">
                                    <option value="BOBINA">Bobina (PT/WIP)</option>
                                    <option value="INSUMO_PALLET">Insumo: Pallets (Por Piezas)</option>
                                    <option value="INSUMO_GENERAL">Insumo: General (Lote, Peso, Bultos)</option>
                                    <option value="OTHER">Otro Material/Insumo</option>
                                </select>
                               
                                <label class="block mb-2 text-sm font-medium">Nombre / SKU ID:</label>
                                <input type="text" id="inv-name" class="control-input mb-3" placeholder="Ej: PT-LOTE-001 / Bobina 98765" required>
                               
                                <!-- *** GRUPOS DE CAMPOS DINÁMICOS *** -->
                               
                                <!-- 4.1 Campos de BOBINA (Producto Terminado/WIP) -->
                                <div id="fields-bobina" class="space-y-3">
                                    <label class="block mb-1 text-sm font-medium">Descripción de Bobina:</label>
                                    <input type="text" id="inv-desc-bobina" class="control-input" placeholder="Ej: Bobina Film 250 micras" required>
                                    <label class="block mb-1 text-sm font-medium">Dimensiones de Bobina:</label>
                                    <input type="text" id="inv-dims-bobina" class="control-input" placeholder="Ej: 1000mm x 500m" required>
                                    <div class="grid grid-cols-2 gap-3">
                                        <div>
                                            <label class="block mb-1 text-sm font-medium">Total Paquetes (Rollos/Pallets):</label>
                                            <input type="number" id="inv-packs-bobina" class="control-input" placeholder="5" required>
                                        </div>
                                        <div>
                                            <label class="block mb-1 text-sm font-medium">Total Piezas / Unidades:</label>
                                            <input type="number" id="inv-pieces-bobina" class="control-input" placeholder="50" required>
                                        </div>
                                    </div>
                                </div>
                               
                                <!-- 4.2 Campos de INSUMO GENERAL (Lote, Proveedor, Bultos, Peso) -->
                                <div id="fields-insumo-general" class="space-y-3 hidden">
                                    <label class="block mb-1 text-sm font-medium">Lote / ID de Insumo:</label>
                                    <input type="text" id="inv-lote-insumo" class="control-input" placeholder="Ej: LOTE-2024-AD34" required>
                                    <label class="block mb-1 text-sm font-medium">Proveedor:</label>
                                    <input type="text" id="inv-supplier" class="control-input" placeholder="Ej: Químicos Alfa S.A." required>
                                    <div class="grid grid-cols-2 gap-3">
                                        <div>
                                            <label class="block mb-1 text-sm font-medium">Total Bultos/Cajas:</label>
                                            <input type="number" id="inv-bultos-insumo" class="control-input" placeholder="10" required>
                                        </div>
                                        <div>
                                            <label class="block mb-1 text-sm font-medium">Peso Neto (Kg):</label>
                                            <input type="number" step="0.01" id="inv-weight-insumo" class="control-input" placeholder="150.50" required>
                                        </div>
                                    </div>
                                </div>
                               
                                <!-- 4.3 Campos de INSUMO PALLET (Por Piezas) -->
                                <div id="fields-insumo-pallet" class="space-y-3 hidden">
                                    <label class="block mb-1 text-sm font-medium">Proveedor:</label>
                                    <input type="text" id="inv-supplier-pallet" class="control-input" placeholder="Ej: Pallets Rápido S.A." required>
                                    <label class="block mb-1 text-sm font-medium">Total Piezas / Pallets:</label>
                                    <input type="number" id="inv-pieces-pallet" class="control-input" placeholder="500" required>
                                </div>
                               
                                <!-- 4.4 Campos para OTRO MATERIAL -->
                                <div id="fields-other" class="space-y-3 hidden">
                                    <label class="block mb-1 text-sm font-medium">Descripción Adicional:</label>
                                    <textarea id="inv-desc-other" class="control-input h-16" placeholder="Material de Limpieza - Lote 123" required></textarea>
                                </div>
                               
                                <div id="dynamic-fields-alert" class="text-xs text-red-500 mt-2 font-medium hidden">
                                    Por favor, selecciona el "Tipo Específico de Material" para ver los campos requeridos.
                                </div>

                                <button type="submit" id="submit-inventory" class="w-full py-3 action-button-green mt-4 transition">Guardar/Actualizar Inventario (ITR)</button>
                            </form>
                        </div>
                    </div>

                    <!-- COLUMNA 3: OUTBOUND Y DESPERDICIOS -->
                    <div class="space-y-6">
                        <p class="flow-title border-red-400">OUTBOUND & DESPERDICIOS</p>

                        <!-- 5. Módulo V: Tarea de Surtido/Picking (LMS) -->
                        <div class="card p-5 rounded-xl bg-white border-t-4 border-blue-600">
                            <h3 class="text-xl font-bold mb-4 text-blue-700">5. Tarea de Surtido / Picking (LMS)</h3>
                            <p class="text-sm text-gray-500 mb-3">Registra una tarea de movimiento (PT a embarque, Insumo a producción).</p>
                            <!-- MANTENIENDO EL ONSUBMIT -->
                            <form id="task-form" onsubmit="event.preventDefault(); createPickingTask()">
                                <label class="block mb-2 text-sm font-medium">ID de Tarea:</label>
                                <input type="text" id="task-id" class="control-input mb-3" placeholder="Ej: TASK-0059" required>
                                <label class="block mb-2 text-sm font-medium">SKU / Material a Surtir:</label>
                                <input type="text" id="task-sku" class="control-input mb-3" placeholder="Ej: PT-LOTE-001" required>
                                <label class="block mb-2 text-sm font-medium">Ubicación Origen:</label>
                                <input type="text" id="task-source-loc" class="control-input mb-3" placeholder="Ej: A01-B05-L02" required>
                                <label class="block mb-2 text-sm font-medium">Ubicación Destino:</label>
                                <input type="text" id="task-dest-loc" class="control-input mb-3" placeholder="Ej: STAGE-EMBARQUE / PROD-LINE-02" required>
                                <label class="block mb-2 text-sm font-medium">Cantidad Requerida:</label>
                                <input type="number" id="task-qty" class="control-input mb-4" placeholder="10" required>
                                <!-- BOTÓN NEUMÓRFICO DE ACCIÓN -->
                                <button type="submit" class="w-full py-3 action-button-blue transition">Crear/Asignar Tarea de Surtido</button>
                            </form>
                        </div>

                        <!-- 6. Módulo VI: Registro de Embarque (FLOW) -->
                        <div class="card p-5 rounded-xl bg-white border-t-4 border-orange-600">
                            <h3 class="text-xl font-bold mb-4 text-orange-700">6. Registro de Embarque (FLOW)</h3>
                            <p class="text-sm text-gray-500 mb-3">Finaliza la salida de Producto Terminado hacia el cliente.</p>
                            <!-- MANTENIENDO EL ONSUBMIT -->
                            <form id="shipment-form" onsubmit="event.preventDefault(); registerShipment()">
                                <label class="block mb-2 text-sm font-medium">ID de Cliente / Orden:</label>
                                <input type="text" id="ship-client-id" class="control-input mb-3" placeholder="Ej: CLIENTE-MX-01 / VENTA-012" required>
                                <label class="block mb-2 text-sm font-medium">SKUs Embarcados (Lista Separada por comas):</label>
                                <textarea id="ship-skus" class="control-input mb-3 h-16" placeholder="PT-LOTE-001 (5), PT-LOTE-002 (10)" required></textarea>
                                <label class="block mb-2 text-sm font-medium">No. de Pallets / Bultos Totales:</label>
                                <input type="number" id="ship-total-packages" class="control-input mb-4" placeholder="15" required>
                                <!-- BOTÓN NEUMÓRFICO DE ACCIÓN -->
                                <button type="submit" class="w-full py-3 action-button-orange transition">Registrar Embarque (Salida)</button>
                            </form>
                        </div>

                        <!-- 7. Módulo VII: Gestión de Desperdicios -->
                        <div class="card p-5 rounded-xl bg-white border-t-4 border-red-600">
                            <h3 class="text-xl font-bold mb-4 text-red-700">7. Gestión de Desperdicios</h3>
                            <p class="text-sm text-gray-500 mb-3">Registra los bultos/peso de desperdicio generado.</p>
                            <!-- MANTENIENDO EL ONSUBMIT -->
                            <form id="waste-form" onsubmit="event.preventDefault(); registerWaste()">
                                <label class="block mb-2 text-sm font-medium">Tipo de Desperdicio:</label>
                                <input type="text" id="waste-type" class="control-input mb-3" placeholder="Ej: Plástico, Química, Etc." required>
                                <label class="block mb-2 text-sm font-medium">Bultos / Paquetes:</label>
                                <input type="number" id="waste-bultos" class="control-input mb-3" placeholder="2" required>
                                <label class="block mb-2 text-sm font-medium">Peso Registrado (Kg):</label>
                                <input type="number" step="0.01" id="waste-weight" class="control-input mb-4" placeholder="50.75" required>
                                <!-- BOTÓN NEUMÓRFICO DE ACCIÓN -->
                                <button type="submit" class="w-full py-3 action-button-red transition">Registrar Desperdicio</button>
                            </form>
                        </div>
                    </div>
                </div>

                <!-- Mensaje de Control -->
                <div id="data-control-message" class="hidden p-4 rounded-xl mt-6 border-l-4 font-bold" role="alert">
                    Mensaje del sistema...
                </div>
            </div>
        </div>
    </div>
   
<!-- LÓGICA DE FIREBASE Y JS - ACTUALIZADA PARA COLABORACIÓN -->
<script type="module">
    // ----------------------------------------------------------------------
    // --- FIREBASE SETUP (Mandatory Global Variables) ---
    // ----------------------------------------------------------------------
    // These variables are provided by the canvas environment.
    const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';
    const firebaseConfig = JSON.parse(typeof __firebase_config !== 'undefined' ? __firebase_config : '{}');
    const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;

    import { initializeApp } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-app.js";
    import {
        getAuth,
        signInAnonymously,
        signInWithCustomToken,
        onAuthStateChanged
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-auth.js";
    import {
        getFirestore,
        doc,
        addDoc,
        setDoc,
        onSnapshot,
        collection,
        query,
        where,
        getDocs,
        serverTimestamp,
        setLogLevel
    } from "https://www.gstatic.com/firebasejs/11.6.1/firebase-firestore.js";

    // Initialize Firebase
    let app, db, auth, userId;
    setLogLevel('Debug'); // For mandatory debugging

    // Global Collections
    const COLLECTION_INVENTORY = 'inventory';
    const COLLECTION_TASKS = 'tasks';
    const COLLECTION_SHIPMENTS = 'shipments';
    const COLLECTION_WASTE = 'waste';
    const COLLECTION_RECEIVING = 'receiving';
    const COLLECTION_QUALITY = 'quality';
    const COLLECTION_FG = 'finished_goods';

    // State Variables (in-memory)
    let inventoryData = [];
    let tasksData = [];
    let shipmentsData = [];
    let wasteData = [];

    // Utility function to get the shared public collections path
    // *** MODIFICACIÓN CLAVE PARA COLABORACIÓN ***
    function getCollectionPath(collectionName) {
        // Public data storage path: /artifacts/{appId}/public/data/{collectionName}
        return `artifacts/${appId}/public/data/${collectionName}`;
    }

    // ----------------------------------------------------------------------
    // --- AUTHENTICATION & INITIALIZATION ---
    // ----------------------------------------------------------------------

    async function initializeFirebase() {
        try {
            if (!firebaseConfig || Object.keys(firebaseConfig).length === 0) {
                console.error("Firebase config is missing or empty. Cannot initialize.");
                document.getElementById('loading-overlay').textContent = "ERROR: Configuración de Firebase no encontrada.";
                return;
            }

            app = initializeApp(firebaseConfig);
            db = getFirestore(app);
            auth = getAuth(app);

            // 1. Sign in using the custom token or anonymously
            if (initialAuthToken) {
                await signInWithCustomToken(auth, initialAuthToken);
                console.log("Signed in with Custom Token.");
            } else {
                await signInAnonymously(auth);
                console.log("Signed in Anonymously.");
            }

            // 2. Set up Auth State Listener
            onAuthStateChanged(auth, (user) => {
                if (user) {
                    userId = user.uid;
                    document.getElementById('auth-status').textContent = 'Conectado';
                    document.getElementById('user-id-display').textContent = userId;
                   
                    // 3. Start real-time data listeners only after authentication
                    startDataListeners();
                } else {
                    document.getElementById('auth-status').textContent = 'Desconectado';
                    document.getElementById('user-id-display').textContent = 'N/A';
                    userId = null;
                }
               
                // 4. Hide loading overlay
                document.getElementById('loading-overlay').classList.add('hidden');
            });

        } catch (error) {
            console.error("Error during Firebase initialization or sign-in:", error);
            document.getElementById('loading-overlay').textContent = `ERROR de Inicialización: ${error.message}`;
        }
    }

    // ----------------------------------------------------------------------
    // --- REAL-TIME DATA LISTENERS (onSnapshot) ---
    // ----------------------------------------------------------------------

    function startDataListeners() {
        if (!userId) return;

        // Inventory Listener (ITR)
        onSnapshot(collection(db, getCollectionPath(COLLECTION_INVENTORY)), (snapshot) => {
            inventoryData = snapshot.docs.map(doc => ({ id: [doc.id](http://doc.id/), ...doc.data() }));
            renderInventoryList();
            updateDashboardMetrics();
            updateInventoryChart();
            console.log("ITR Data Updated:", inventoryData.length, "items.");
        }, (error) => {
            console.error("Error fetching ITR data:", error);
        });

        // Tasks Listener (LMS)
        onSnapshot(collection(db, getCollectionPath(COLLECTION_TASKS)), (snapshot) => {
            tasksData = snapshot.docs.map(doc => ({ id: [doc.id](http://doc.id/), ...doc.data() }));
            renderActiveTasksList();
            updateTasksChart();
            console.log("LMS Data Updated:", tasksData.length, "tasks.");
        }, (error) => {
            console.error("Error fetching LMS data:", error);
        });

        // Shipments Listener (FLOW)
        onSnapshot(collection(db, getCollectionPath(COLLECTION_SHIPMENTS)), (snapshot) => {
            shipmentsData = snapshot.docs.map(doc => ({ id: [doc.id](http://doc.id/), ...doc.data() }));
            renderShipmentsList();
            console.log("Shipments Data Updated:", shipmentsData.length, "records.");
        }, (error) => {
            console.error("Error fetching Shipments data:", error);
        });

        // Waste Listener
        onSnapshot(collection(db, getCollectionPath(COLLECTION_WASTE)), (snapshot) => {
            wasteData = snapshot.docs.map(doc => ({ id: [doc.id](http://doc.id/), ...doc.data() }));
            updateWasteMetrics();
            updateWasteChart();
            console.log("Waste Data Updated:", wasteData.length, "records.");
        }, (error) => {
            console.error("Error fetching Waste data:", error);
        });
    }

    // ----------------------------------------------------------------------
    // --- WMS FLOW REGISTRATION FUNCTIONS (Create/Update Records) ---
    // ----------------------------------------------------------------------

    // Utility for showing system messages (replaced alerts)
    function showMessage(type, text) {
        const msgElement = document.getElementById('data-control-message');
        msgElement.classList.remove('hidden', 'success', 'error');
        msgElement.classList.add(type);
        msgElement.textContent = text;
        setTimeout(() => {
            msgElement.classList.add('hidden');
        }, 5000);
    }

    // Módulo I: Recepción de Material
    async function registerReceiving() {
        const ocId = document.getElementById('rec-oc-id').value;
        const skuId = document.getElementById('rec-sku-id').value;
        const qty = parseInt(document.getElementById('rec-qty').value);

        if (!ocId || !skuId || isNaN(qty) || qty <= 0) {
            return showMessage('error', 'Error: Complete todos los campos de Recepción correctamente.');
        }

        try {
            await addDoc(collection(db, getCollectionPath(COLLECTION_RECEIVING)), {
                ocId,
                skuId,
                qty,
                timestamp: serverTimestamp(),
                status: 'RECEIVED'
            });
            showMessage('success', `Recepción de SKU ${skuId} (${qty} unidades) registrada con éxito.`);
            document.getElementById('receiving-form').reset();
        } catch (error) {
            console.error("Error al registrar recepción:", error);
            showMessage('error', `Error al registrar recepción: ${error.message}`);
        }
    }

    // Módulo II: Inspección de Calidad (QC)
    async function registerQualityCheck() {
        const materialId = document.getElementById('qc-material-id').value;
        const result = document.getElementById('qc-result').value;

        if (!materialId || !result) {
            return showMessage('error', 'Error: Complete todos los campos de Calidad.');
        }

        try {
            await addDoc(collection(db, getCollectionPath(COLLECTION_QUALITY)), {
                materialId,
                result,
                timestamp: serverTimestamp(),
                inspectorId: userId
            });
            showMessage('success', `Resultado de Calidad (${result}) para ${materialId} registrado.`);
            document.getElementById('quality-form').reset();
        } catch (error) {
            console.error("Error al registrar calidad:", error);
            showMessage('error', `Error al registrar calidad: ${error.message}`);
        }
    }

    // Módulo III: REGISTRO DE PRODUCTO TERMINADO (FG)
    async function registerFinishedGood() {
        const skuId = document.getElementById('fg-sku-id').value;
        const date = document.getElementById('fg-date').value;
        const shift = document.getElementById('fg-shift').value;
        const machine = document.getElementById('fg-machine').value;
        const dimensions = document.getElementById('fg-dimensions').value;
        const total = parseInt(document.getElementById('fg-total').value);
        const incidents = document.getElementById('fg-incidents').value;

        if (!skuId || !date || !shift || !machine || !dimensions || isNaN(total) || total <= 0 || !incidents) {
            return showMessage('error', 'Error: Complete todos los campos de Producto Terminado correctamente.');
        }

        try {
            await addDoc(collection(db, getCollectionPath(COLLECTION_FG)), {
                skuId, date, shift, machine, dimensions, total, incidents,
                timestamp: serverTimestamp(),
                status: 'CREATED' // Listo para ser movido a ITR
            });
            showMessage('success', `Lote ${skuId} (FG) registrado en producción.`);
            document.getElementById('fg-form').reset();
            document.getElementById('fg-date').value = new Date().toISOString().substring(0, 10);
        } catch (error) {
            console.error("Error al registrar FG:", error);
            showMessage('error', `Error al registrar FG: ${error.message}`);
        }
    }

    // Módulo IV: Gestión de Inventario (ITR) - Asignación/Stock
    async function createInventoryRecord() {
        const location = document.getElementById('inv-location').value;
        const materialType = document.getElementById('inv-material-type').value;
        const name = document.getElementById('inv-name').value;
        let inventoryData = { location, materialType, name, timestamp: serverTimestamp() };
        let isValid = true;

        // Collect dynamic fields based on material type
        switch (materialType) {
            case 'BOBINA':
                inventoryData.description = document.getElementById('inv-desc-bobina').value;
                inventoryData.dimensions = document.getElementById('inv-dims-bobina').value;
                inventoryData.packs = parseInt(document.getElementById('inv-packs-bobina').value);
                inventoryData.pieces = parseInt(document.getElementById('inv-pieces-bobina').value);
                if (!inventoryData.description || !inventoryData.dimensions || isNaN(inventoryData.packs) || isNaN(inventoryData.pieces)) isValid = false;
                break;
            case 'INSUMO_GENERAL':
                inventoryData.lote = document.getElementById('inv-lote-insumo').value;
                inventoryData.supplier = document.getElementById('inv-supplier').value;
                inventoryData.bultos = parseInt(document.getElementById('inv-bultos-insumo').value);
                inventoryData.weight = parseFloat(document.getElementById('inv-weight-insumo').value);
                if (!inventoryData.lote || !inventoryData.supplier || isNaN(inventoryData.bultos) || isNaN(inventoryData.weight)) isValid = false;
                break;
            case 'INSUMO_PALLET':
                inventoryData.supplier = document.getElementById('inv-supplier-pallet').value;
                inventoryData.pieces = parseInt(document.getElementById('inv-pieces-pallet').value);
                if (!inventoryData.supplier || isNaN(inventoryData.pieces)) isValid = false;
                break;
            case 'OTHER':
                inventoryData.description = document.getElementById('inv-desc-other').value;
                if (!inventoryData.description) isValid = false;
                break;
            default:
                isValid = false;
        }

        if (!location || !name || !isValid) {
            return showMessage('error', 'Error: Complete todos los campos de Inventario correctamente, incluyendo los campos específicos para el Tipo de Material.');
        }

        try {
            // Check if location already exists to determine Add or Update
            const q = query(collection(db, getCollectionPath(COLLECTION_INVENTORY)), where("location", "==", location));
            const snapshot = await getDocs(q);
           
            if (snapshot.empty) {
                // Add new document if location is unique
                await addDoc(collection(db, getCollectionPath(COLLECTION_INVENTORY)), inventoryData);
                showMessage('success', `Nuevo registro de Inventario creado en ${location}.`);
            } else {
                // Update existing document
                const docId = snapshot.docs[0].id;
                // Using setDoc with merge to ensure no fields are lost, though only one record per location is assumed
                await setDoc(doc(db, getCollectionPath(COLLECTION_INVENTORY), docId), inventoryData, { merge: true });
                showMessage('success', `Registro de Inventario en ${location} actualizado.`);
            }

            document.getElementById('inventory-form').reset();
            toggleInventoryFields(); // Reset dynamic fields display

        } catch (error) {
            console.error("Error al gestionar inventario:", error);
            showMessage('error', `Error al gestionar inventario: ${error.message}`);
        }
    }

    // Módulo V: Tarea de Surtido/Picking (LMS)
    async function createPickingTask() {
        const taskId = document.getElementById('task-id').value;
        const sku = document.getElementById('task-sku').value;
        const sourceLoc = document.getElementById('task-source-loc').value;
        const destLoc = document.getElementById('task-dest-loc').value;
        const qty = parseInt(document.getElementById('task-qty').value);

        if (!taskId || !sku || !sourceLoc || !destLoc || isNaN(qty) || qty <= 0) {
            return showMessage('error', 'Error: Complete todos los campos de Tarea de Surtido correctamente.');
        }

        try {
            await addDoc(collection(db, getCollectionPath(COLLECTION_TASKS)), {
                taskId,
                sku,
                sourceLoc,
                destLoc,
                qty,
                timestamp: serverTimestamp(),
                status: 'PENDING'
            });
            showMessage('success', `Tarea de Surtido ${taskId} creada para SKU ${sku}.`);
            document.getElementById('task-form').reset();
        } catch (error) {
            console.error("Error al crear tarea:", error);
            showMessage('error', `Error al crear tarea: ${error.message}`);
        }
    }

    // Módulo VI: Registro de Embarque (FLOW)
    async function registerShipment() {
        const clientId = document.getElementById('ship-client-id').value;
        const skus = document.getElementById('ship-skus').value;
        const totalPackages = parseInt(document.getElementById('ship-total-packages').value);

        if (!clientId || !skus || isNaN(totalPackages) || totalPackages <= 0) {
            return showMessage('error', 'Error: Complete todos los campos de Embarque correctamente.');
        }

        try {
            await addDoc(collection(db, getCollectionPath(COLLECTION_SHIPMENTS)), {
                clientId,
                skus,
                totalPackages,
                timestamp: serverTimestamp(),
                status: 'COMPLETED'
            });
            showMessage('success', `Embarque registrado para cliente ${clientId} con ${totalPackages} bultos.`);
            document.getElementById('shipment-form').reset();
        } catch (error) {
            console.error("Error al registrar embarque:", error);
            showMessage('error', `Error al registrar embarque: ${error.message}`);
        }
    }

    // Módulo VII: Gestión de Desperdicios
    async function registerWaste() {
        const type = document.getElementById('waste-type').value;
        const bultos = parseInt(document.getElementById('waste-bultos').value);
        const weight = parseFloat(document.getElementById('waste-weight').value);

        if (!type || isNaN(bultos) || bultos <= 0 || isNaN(weight) || weight <= 0) {
            return showMessage('error', 'Error: Complete todos los campos de Desperdicios correctamente.');
        }

        try {
            await addDoc(collection(db, getCollectionPath(COLLECTION_WASTE)), {
                type,
                bultos,
                weight,
                timestamp: serverTimestamp()
            });
            showMessage('success', `Desperdicio de ${weight} Kg registrado.`);
            document.getElementById('waste-form').reset();
        } catch (error) {
            console.error("Error al registrar desperdicio:", error);
            showMessage('error', `Error al registrar desperdicio: ${error.message}`);
        }
    }


    // ----------------------------------------------------------------------
    // --- RENDERING & DASHBOARD FUNCTIONS (Visualization) ---
    // ----------------------------------------------------------------------

    function updateDashboardMetrics() {
        // Tasa de Picking y Ahorro por Interleaving (Dummy data, as logic is not defined)
        document.getElementById('picking-rate').textContent = (Math.random() * 50 + 20).toFixed(0);
        document.getElementById('interleaving-savings').textContent = (Math.random() * 5).toFixed(1) + '%';
    }

    function updateWasteMetrics() {
        const totalBultos = wasteData.reduce((sum, item) => sum + (item.bultos || 0), 0);
        const totalWeight = wasteData.reduce((sum, item) => sum + (item.weight || 0), 0);
       
        document.getElementById('total-waste-bultos').textContent = totalBultos.toFixed(0);
        document.getElementById('total-waste-weight').textContent = totalWeight.toFixed(2);
    }

    // Chart.js instance variables
    let inventoryChartInstance, tasksChartInstance, wasteChartInstance;

    function updateInventoryChart() {
        const inventoryByType = inventoryData.reduce((acc, item) => {
            const type = item.materialType || 'UNKNOWN';
            acc[type] = (acc[type] || 0) + 1;
            return acc;
        }, {});

        const labels = Object.keys(inventoryByType);
        const data = Object.values(inventoryByType);

        const chartConfig = {
            type: 'polarArea',
            data: {
                labels: labels,
                datasets: [{
                    data: data,
                    backgroundColor: [
                        'rgba(59, 130, 246, 0.7)', // blue
                        'rgba(16, 185, 129, 0.7)', // green
                        'rgba(245, 158, 11, 0.7)', // yellow
                        'rgba(239, 68, 68, 0.7)', // red
                        'rgba(99, 102, 241, 0.7)', // indigo
                    ],
                    borderColor: '#E0E5EC',
                    borderWidth: 2,
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: {
                        position: 'top',
                    },
                    title: {
                        display: false
                    }
                },
                scales: {
                    r: {
                        grid: { color: '#D1D9E6' },
                        angleLines: { color: '#D1D9E6' },
                        pointLabels: { display: false }
                    }
                }
            }
        };

        if (inventoryChartInstance) {
            inventoryChartInstance.data.labels = labels;
            inventoryChartInstance.data.datasets[0].data = data;
            inventoryChartInstance.update();
        } else {
            inventoryChartInstance = new Chart(
                document.getElementById('inventory-chart'),
                chartConfig
            );
        }
    }

    function updateTasksChart() {
        const tasksByType = tasksData.reduce((acc, item) => {
            const status = item.status || 'PENDING'; // Assuming tasks are PENDING by default
            const type = item.destLoc.includes('EMBARQUE') ? 'Picking (Outbound)' : 'Replenishment (Inbound)';
            acc[type] = (acc[type] || 0) + 1;
            return acc;
        }, {});
       
        const labels = Object.keys(tasksByType);
        const data = Object.values(tasksByType);

        const chartConfig = {
            type: 'bar',
            data: {
                labels: labels,
                datasets: [{
                    data: data,
                    backgroundColor: ['#3B82F6', '#10B981'],
                    borderColor: '#E0E5EC',
                    borderWidth: 1
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                plugins: {
                    legend: { display: false },
                    title: { display: false }
                },
                scales: {
                    x: { grid: { display: false } },
                    y: { beginAtZero: true, grid: { color: '#D1D9E6' } }
                }
            }
        };

        if (tasksChartInstance) {
            tasksChartInstance.data.labels = labels;
            tasksChartInstance.data.datasets[0].data = data;
            tasksChartInstance.update();
        } else {
            tasksChartInstance = new Chart(
                document.getElementById('tasks-chart'),
                chartConfig
            );
        }
    }

    function updateWasteChart() {
        const currentWaste = wasteData.reduce((sum, item) => sum + (item.weight || 0), 0);
        const target = 5000;
        const remaining = Math.max(0, target - currentWaste);

        const chartConfig = {
            type: 'doughnut',
            data: {
                labels: ['Desperdicio Actual (Kg)', 'Objetivo Restante (Kg)'],
                datasets: [{
                    data: [currentWaste, remaining],
                    backgroundColor: ['#EF4444', '#D1D9E6'], // Red and soft background
                    borderColor: '#E0E5EC',
                    borderWidth: 2
                }]
            },
            options: {
                responsive: true,
                maintainAspectRatio: false,
                cutout: '75%',
                plugins: {
                    legend: {
                        position: 'bottom',
                    },
                    title: {
                        display: false
                    }
                }
            }
        };

        if (wasteChartInstance) {
            wasteChartInstance.data.datasets[0].data = [currentWaste, remaining];
            wasteChartInstance.update();
        } else {
            wasteChartInstance = new Chart(
                document.getElementById('waste-chart'),
                chartConfig
            );
        }
        document.getElementById('waste-target').textContent = `${target} Kg`;
    }

    function renderInventoryList() {
        const list = document.getElementById('inventory-list');
        list.innerHTML = '';
        document.getElementById('inv-count').textContent = inventoryData.length;

        if (inventoryData.length === 0) {
            list.innerHTML = '<p class="text-gray-500 italic">No hay inventario registrado.</p>';
            return;
        }

        const ul = document.createElement('ul');
        ul.className = 'space-y-2';

        inventoryData.forEach(item => {
            const li = document.createElement('li');
            li.className = 'p-3 rounded-lg shadow-neumorphic-hover border-l-4 border-green-500 transition cursor-pointer neumorphic-bg';
            li.innerHTML = `
                <div class="font-bold text-gray-800">${item.location} - ${[item.name](http://item.name/)}</div>
                <div class="text-xs text-gray-600">Tipo: ${item.materialType} | Pzas/Bultos: ${item.pieces || item.bultos || 'N/A'}</div>
                ${item.weight ? `<div class="text-xs text-gray-600">Peso: ${item.weight} Kg</div>` : ''}
            `;
            ul.appendChild(li);
        });
        list.appendChild(ul);
    }

    function renderActiveTasksList() {
        const list = document.getElementById('active-tasks-list');
        list.innerHTML = '';
        const activeTasks = tasksData.filter(t => t.status === 'PENDING');
        document.getElementById('task-count').textContent = activeTasks.length;

        if (activeTasks.length === 0) {
            list.innerHTML = '<p class="text-gray-500 italic">No hay tareas de surtido pendientes.</p>';
            return;
        }

        const ul = document.createElement('ul');
        ul.className = 'space-y-2';

        activeTasks.forEach(task => {
            const li = document.createElement('li');
            li.className = 'p-3 rounded-lg shadow-neumorphic-hover border-l-4 border-blue-500 transition cursor-pointer neumorphic-bg';
            li.innerHTML = `
                <div class="font-bold text-gray-800">${task.taskId} - ${task.sku}</div>
                <div class="text-xs text-gray-600">${task.sourceLoc} -> ${task.destLoc} (${task.qty} unid.)</div>
                <div class="text-xs text-red-500 font-medium">${task.status}</div>
            `;
            ul.appendChild(li);
        });
        list.appendChild(ul);
    }

    function renderShipmentsList() {
        const list = document.getElementById('shipments-list');
        list.innerHTML = '';
        document.getElementById('shipment-count').textContent = shipmentsData.length;

        if (shipmentsData.length === 0) {
            list.innerHTML = '<p class="text-gray-500 italic">No hay registros de embarque recientes.</p>';
            return;
        }

        const ul = document.createElement('ul');
        ul.className = 'space-y-2';

        // Show last 10 shipments
        shipmentsData.slice(-10).reverse().forEach(shipment => {
            const li = document.createElement('li');
            li.className = 'p-3 rounded-lg shadow-neumorphic-hover border-l-4 border-orange-500 transition cursor-pointer neumorphic-bg';
            li.innerHTML = `
                <div class="font-bold text-gray-800">Cliente: ${shipment.clientId}</div>
                <div class="text-xs text-gray-600">SKUs: ${shipment.skus}</div>
                <div class="text-xs text-gray-600">Bultos Totales: ${shipment.totalPackages}</div>
            `;
            ul.appendChild(li);
        });
        list.appendChild(ul);
    }

    // ----------------------------------------------------------------------
    // --- UI CONTROL FUNCTIONS ---
    // ----------------------------------------------------------------------
   
    // Original function for tab switching
    window.openTab = function(tabName) {
        // Hide all tab content
        document.querySelectorAll('.tab-content').forEach(tab => {
            tab.classList.add('hidden');
        });

        // Deactivate all buttons
        document.querySelectorAll('.tab-button').forEach(btn => {
            btn.classList.remove('active');
        });

        // Show the selected tab content
        document.getElementById(tabName).classList.remove('hidden');

        // Set the active button
        const activeBtn = document.querySelector(`.tab-button[onclick="openTab('${tabName}')"]`);
        if (activeBtn) {
            activeBtn.classList.add('active');
        }
    }

    // Original function for toggling inventory fields
    window.toggleInventoryFields = function() {
        const type = document.getElementById('inv-material-type').value;
       
        document.getElementById('fields-bobina').classList.add('hidden');
        document.getElementById('fields-insumo-general').classList.add('hidden');
        document.getElementById('fields-insumo-pallet').classList.add('hidden');
        document.getElementById('fields-other').classList.add('hidden');
        document.getElementById('dynamic-fields-alert').classList.add('hidden');

        switch (type) {
            case 'BOBINA':
                document.getElementById('fields-bobina').classList.remove('hidden');
                break;
            case 'INSUMO_GENERAL':
                document.getElementById('fields-insumo-general').classList.remove('hidden');
                break;
            case 'INSUMO_PALLET':
                document.getElementById('fields-insumo-pallet').classList.remove('hidden');
                break;
            case 'OTHER':
                document.getElementById('fields-other').classList.remove('hidden');
                break;
            default:
                document.getElementById('dynamic-fields-alert').classList.remove('hidden');
        }
    }

    // Initialization Call
    window.onload = function() {
        initializeFirebase();
        openTab('data-management'); // Default tab on load
        toggleInventoryFields(); // Set initial state of dynamic form
    };

    // Expose WMS functions globally for onsubmit attributes
    window.registerReceiving = registerReceiving;
    window.registerQualityCheck = registerQualityCheck;
    window.registerFinishedGood = registerFinishedGood;
    window.createInventoryRecord = createInventoryRecord;
    window.createPickingTask = createPickingTask;
    window.registerShipment = registerShipment;
    window.registerWaste = registerWaste;
</script>
</body>
</html>