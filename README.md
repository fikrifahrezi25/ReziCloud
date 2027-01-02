# ReziCloud

**Akses Model AI via 1 API, Bayar Pakai Rupiah.**

**ReziCloud** adalah layanan *OpenAI-compatible AI API Gateway* asal Indonesia yang memudahkan developer, mahasiswa, kreator, dan bisnis lokal mengakses berbagai model AI melalui satu endpoint tunggal—tanpa perlu kartu kredit USD dan tanpa komitmen langganan bulanan.

* **Website:** https://rezicloud.my.id
* **API Base URL:** `https://api.rezicloud.my.id/v1`

---

## Mengapa Memilih ReziCloud?

* **Bayar Pakai Rupiah (QRIS & Transfer Lokal):** Isi saldo mulai dari **Rp10.000** tanpa repot verifikasi kartu kredit internasional.
* **Pay-As-You-Go Transparan:** Saldo hanya dipotong sesuai jumlah token aktual (`prompt_tokens` + `completion_tokens`) yang digunakan. Tidak ada biaya bulanan tersembunyi.
* **Saldo Aktif Selamanya:** Saldo yang sudah di-top-up **tidak memiliki masa hangus** dan dapat digunakan kapan saja sesuai kebutuhan proyek Anda. *(Saldo bersifat non-refundable.)*
* **OpenAI-Compatible (Plug & Play):** Cukup ganti `base_url` dan `api_key` pada SDK OpenAI, LangChain, atau `curl` yang sudah Anda gunakan.

---

## Daftar Model & Harga (Rupiah)

Seluruh harga dihitung secara transparan per **1.000.000 token** menggunakan kurs acuan **Rp18.487/USD** (sudah termasuk margin layanan). Anda bebas berpindah-pindah model hanya dengan satu API key.

| Model | Model ID | Provider | Kategori | Input / 1M Token | Output / 1M Token |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **Nemotron 3.5 Lightning** | `nvidia/nemotron-3.5-lightning` | NVIDIA | Termurah | Rp1.081 | Rp3.965 |
| **Hy4 Flash** | `tencent/hy4-flash` | Tencent | Termurah | Rp1.682 | Rp6.753 |
| **GPT-6 Luna** | `openai/gpt-6-luna` | OpenAI | Populer | Rp1.802 | Rp9.012 |
| **GLM-5.3-Flash** | `z-ai/glm-5.3-flash` | Z.ai | Konteks Besar | Rp2.704 | Rp9.012 |
| **Llama 4 Maverick** | `meta/llama-4-maverick` | Meta | Seimbang | Rp4.506 | Rp18.025 |
| **GPT-5.4 Nano** | `openai/gpt-5.4-nano` | OpenAI | Presisi | Rp3.605 | Rp22.531 |
| **DeepSeek V4.1 Flash** | `deepseek/deepseek-v4.1-flash-1017` | DeepSeek | Coding | Rp5.407 | Rp21.630 |
| **Llama 3.3 70B** | `meta/llama-3.3-70b-instruct` | Meta | Open-Weight | Rp12.798 | Rp12.798 |
| **Mistral Large 3** | `mistralai/mistral-large-3` | Mistral | Reasoning | Rp9.012 | Rp27.037 |

*Catatan: Harga dapat disesuaikan sewaktu-waktu mengikuti perubahan kurs USD/IDR atau pembaruan tarif dari penyedia model upstream.*

---

## Paket Top-Up Saldo

* **Starter — Rp10.000:** Cocok untuk uji coba integrasi, tugas, dan proyek kecil.
* **Popular — Rp25.000:** Pas untuk bot aktif, prototipe aplikasi, dan penggunaan rutin.
* **Builder — Rp50.000:** Ideal untuk proyek aktif dan eksperimen lintas model.

Semua paket langsung membuka akses penuh ke seluruh 9 model tanpa batas waktu.

---

## Cara Menggunakan API Key

1. **Daftar Akun & Buat API Key**  
   Buat akun di [rezicloud.my.id](https://rezicloud.my.id), masuk ke halaman **Console**, lalu buat API key baru. API key utuh hanya ditampilkan **satu kali** saat dibuat—simpan di tempat yang aman.
2. **Top-Up Saldo (Minimal Rp10.000)**  
   Lakukan pengisian saldo untuk mulai mengirim request ke semua model yang tersedia.
3. **Arahkan Request ke ReziCloud**  
   Gunakan API key Anda pada header `Authorization: Bearer <API_KEY>` dengan Base URL:
   ```text
   https://api.rezicloud.my.id/v1
   ```

### Contoh Penggunaan

**Python (OpenAI SDK)**
```python
from openai import OpenAI

client = OpenAI(
    base_url="https://api.rezicloud.my.id/v1",
    api_key="rzc-api-key-anda",
)

response = client.chat.completions.create(
    model="openai/gpt-6-luna",
    stream=False,
    max_tokens=500,
    messages=[
        {"role": "user", "content": "Halo ReziCloud!"}
    ],
)

print(response.choices[0].message.content)
```

**JavaScript / Node.js**
```javascript
const res = await fetch("https://api.rezicloud.my.id/v1/chat/completions", {
  method: "POST",
  headers: {
    "Authorization": "Bearer rzc-api-key-anda",
    "Content-Type": "application/json",
  },
  body: JSON.stringify({
    model: "openai/gpt-6-luna",
    stream: false,
    max_tokens: 500,
    messages: [{ role: "user", content: "Halo ReziCloud!" }],
  }),
});

const data = await res.json();
console.log(data.choices[0].message.content);
```

**cURL**
```bash
curl -X POST https://api.rezicloud.my.id/v1/chat/completions \
  -H "Authorization: Bearer rzc-api-key-anda" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "openai/gpt-6-luna",
    "stream": false,
    "max_tokens": 500,
    "messages": [
      { "role": "user", "content": "Halo ReziCloud!" }
    ]
  }'
```

**Cek Sisa Saldo**
```bash
curl https://api.rezicloud.my.id/v1/balance \
  -H "Authorization: Bearer rzc-api-key-anda"
```

---

## Ketentuan Singkat

* Saldo prabayar **tidak hangus** dan **tidak dapat di-refund** setelah diaktifkan.
* Dilarang menggunakan layanan untuk spam, aktivitas ilegal, atau upaya penyalahgunaan sistem.
* Detail biaya setiap panggilan dapat dipantau langsung di riwayat pemakaian (**Usage Logs**) pada halaman Console maupun lewat header `X-ReziCloud-Cost-IDR`.

---

© 2027 **ReziCloud** (`rezicloud.my.id`) · Built for Indonesian Developers
