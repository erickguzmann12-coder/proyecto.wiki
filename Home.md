<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calculadora de Nómina 2024</title>
    <!-- Estilos simples para que se vea bien en cualquier navegador -->
    <style>
        body { font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif; background-color: #f0f2f5; color: #333; padding: 20px; }
        .container { max-width: 900px; margin: 0 auto; background: white; padding: 30px; border-radius: 12px; box-shadow: 0 4px 6px rgba(0,0,0,0.1); }
        h1 { color: #1a1a1a; border-bottom: 2px solid #eee; padding-bottom: 10px; }
        
        /* Tarjetas de KPI */
        .kpi-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 20px; margin-bottom: 30px; }
        .kpi-card { background: #f8fafc; padding: 20px; border-radius: 8px; border-left: 5px solid #3b82f6; }
        .kpi-card h3 { margin: 0; font-size: 14px; color: #64748b; text-transform: uppercase; }
        .kpi-card p { margin: 10px 0 0 0; font-size: 24px; font-weight: bold; color: #0f172a; }
        .kpi-green { border-left-color: #10b981; }
        .kpi-purple { border-left-color: #8b5cf6; }

        /* Tabla */
        table { width: 100%; border-collapse: collapse; margin-top: 20px; }
        th, td { padding: 12px 15px; text-align: left; border-bottom: 1px solid #e2e8f0; }
        th { background-color: #f1f5f9; font-weight: 600; color: #475569; }
        input[type="number"] { padding: 8px; border: 1px solid #cbd5e1; border-radius: 4px; width: 100px; font-family: monospace; font-size: 14px; }
        input[type="number"]:focus { outline: none; border-color: #3b82f6; box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1); }
        
        .total-row td { font-weight: bold; background-color: #f8fafc; border-top: 2px solid #cbd5e1; }
        .currency::before { content: 'Q '; color: #64748b; font-size: 0.9em; }
    </style>
</head>
<body>

<div class="container">
    <h1>Proyección de Sueldos 2024</h1>
    <p>Edita los valores en la columna "Sueldo Mensual" para recalcular automáticamente.</p>

    <!-- KPIs -->
    <div class="kpi-grid">
        <div class="kpi-card kpi-green">
            <h3>Nómina Mensual</h3>
            <p id="kpi-monthly">Q 0.00</p>
        </div>
        <div class="kpi-card">
            <h3>Proyección Anual</h3>
            <p id="kpi-annual">Q 0.00</p>
        </div>
        <div class="kpi-card kpi-purple">
            <h3>Total Empleados</h3>
            <p id="kpi-count">0</p>
        </div>
    </div>

    <!-- Tabla -->
    <table>
        <thead>
            <tr>
                <th>Puesto / Cargo</th>
                <th style="width: 150px;">Sueldo Mensual</th>
                <th>Sueldo Anual (x12)</th>
            </tr>
        </thead>
        <tbody id="payroll-body">
            <!-- Las filas se generan con JavaScript -->
        </tbody>
        <tfoot>
            <tr class="total-row">
                <td>TOTALES</td>
                <td id="total-monthly" class="currency">0.00</td>
                <td id="total-annual" class="currency">0.00</td>
            </tr>
        </tfoot>
    </table>
</div>

<script>
    // Datos iniciales
    const employees = [
        { id: 1, role: 'Gerente administrador', salary: 6500 },
        { id: 2, role: 'Secretaria', salary: 3100 },
        { id: 3, role: 'Jefe de taller', salary: 5500 },
        { id: 4, role: 'Mecánico 1', salary: 4290 },
        { id: 5, role: 'Mecánico 2', salary: 4290 },
        { id: 6, role: 'Mecánico 3', salary: 2750 },
        { id: 7, role: 'Mecánico 4', salary: 2750 }
    ];

    const tbody = document.getElementById('payroll-body');

    // Función para formatear moneda
    function formatQ(num) {
        return 'Q ' + num.toLocaleString('es-GT', { minimumFractionDigits: 2, maximumFractionDigits: 2 });
    }

    // Función principal de renderizado y cálculo
    function render() {
        tbody.innerHTML = '';
        let totalMonthly = 0;

        employees.forEach((emp, index) => {
            totalMonthly += emp.salary;
            const annual = emp.salary * 12;

            const tr = document.createElement('tr');
            tr.innerHTML = `
                <td>${emp.role}</td>
                <td>
                    <input type="number" value="${emp.salary}" 
                           oninput="updateSalary(${index}, this.value)" 
                           step="50">
                </td>
                <td class="currency">${annual.toLocaleString('es-GT', { minimumFractionDigits: 2 })}</td>
            `;
            tbody.appendChild(tr);
        });

        // Actualizar KPIs y Totales
        const totalAnnual = totalMonthly * 12;
        
        document.getElementById('kpi-monthly').textContent = formatQ(totalMonthly);
        document.getElementById('kpi-annual').textContent = formatQ(totalAnnual);
        document.getElementById('kpi-count').textContent = employees.length;

        document.getElementById('total-monthly').textContent = totalMonthly.toLocaleString('es-GT', { minimumFractionDigits: 2 });
        document.getElementById('total-annual').textContent = totalAnnual.toLocaleString('es-GT', { minimumFractionDigits: 2 });
    }

    // Función para actualizar el dato en memoria
    window.updateSalary = function(index, value) {
        const val = parseFloat(value);
        employees[index].salary = isNaN(val) ? 0 : val;
        render(); // Re-renderizar para actualizar cálculos
    };

    // Inicializar
    render();
</script>

</body>
</html>
