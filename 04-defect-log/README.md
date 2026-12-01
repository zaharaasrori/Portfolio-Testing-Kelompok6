# Defect Log

Folder ini digunakan untuk menyimpan dokumentasi kesalahan (defect) yang ditemukan selama pengujian website Pengajuan Judul Skripsi.

## Daftar Defect

| ID Defect | Deskripsi Defect | Prioritas | Status |
|---|---|---|---|
| BUG-01 | Grafik statistik pada Dashboard Admin tidak tampil meskipun angka statistik tersedia. | Medium | Fixed |

## Keterangan

Defect BUG-01 telah diperbaiki. Bukti sebelum perbaikan disimpan pada folder `03-evidence/EV-BUG-01.jpeg`, sedangkan bukti pengujian ulang disimpan pada `03-evidence/EV-REG-01.jpeg`.



**KODE DEFECT **
Sebelum Perbaikan - Grafik tidak muncul

{{-- Grafik Status --}}
<div class="card border-0 shadow-sm mb-4">
    <div class="card-header bg-dark text-white">
        <strong>Grafik Status Pengajuan</strong>
    </div>
    <div class="card-body d-flex justify-content-center">
        <div style="max-width: 400px; width: 100%;">
            <canvas id="chartStatus"></canvas>
        </div>
    </div>
</div>

{{-- Simulasi error: Chart.js tidak dimuat --}}
@push('scripts')
<script>
    const ctx = document.getElementById('chartStatus');

    // Grafik tidak dapat dibuat karena Chart.js tidak tersedia
    if (typeof Chart === 'undefined') {
        console.error('Chart.js tidak berhasil dimuat.');
    }
</script>
@endpush



**Sesudah Perbaikan**
{{-- Grafik Status --}}
<div class="card border-0 shadow-sm mb-4">
    <div class="card-header bg-dark text-white">
        <strong>Grafik Status Pengajuan</strong>
    </div>
    <div class="card-body d-flex justify-content-center">
        <div style="max-width: 400px; width: 100%;">
            <canvas id="chartStatus"></canvas>
        </div>
    </div>
</div>

{{-- Chart.js dan Grafik Status --}}
@push('scripts')
<script src="https://cdn.jsdelivr.net/npm/chart.js"></script>

<script>
document.addEventListener('DOMContentLoaded', function () {
    const ctx = document.getElementById('chartStatus');

    if (ctx) {
        new Chart(ctx, {
            type: 'doughnut',
            data: {
                labels: ['Disetujui', 'Ditolak', 'Menunggu'],
                datasets: [{
                    data: [
                        {{ $disetujui ?? 0 }},
                        {{ $ditolak ?? 0 }},
                        {{ max(0, ($total ?? 0) - (($disetujui ?? 0) + ($ditolak ?? 0))) }}
                    ],
                    backgroundColor: [
                        '#198754',
                        '#dc3545',
                        '#ffc107'
                    ],
                    borderWidth: 1
                }]
            },
            options: {
                responsive: true,
                plugins: {
                    legend: {
                        position: 'bottom'
                    }
                }
            }
        });
    }
});
</script>
@endpush
