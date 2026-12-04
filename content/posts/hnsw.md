+++
date = '2026-12-04T23:05:51+07:00'
draft = false
title = 'HNSW Algorithm'
tags = ["Pengetahuan","Tech"]
+++

Hierarchical Navigable Small World adalah algoritma indeks berbasis graf untuk pencarian Aproximate Nearest Neighbor (ANN) yang sangat cepat pada data vektor berdimensi tinggi. Algoritma ini memangkas waktu pencarian dari brute-force O(N) menjadi sekitar O(log N) dengan mengorbankan sedikit akurasi (biasanya mencapai recall 90-99%)

Cara Kerja

Menggabungkan dua konsep : Navigable Small World (graf yg menghubungkan titik titik berdekatan dengan jalur lompatan pedek dan jauh) dan Skip List (Struktur berlapis untuk melompati area pencarian secara bertahap)

Parameter Kunci & Tradeoff 
M (atau m) : jumlah maksimum koneksi tiap simpul per lapisan. nilai lebih besar meningkatkan akurasi (recall) tetapi menambah penggunaan memori RAM

efConstruction (ef_construct): Ukuran daftar kandidat saat membangun indeks. Nilai lebih tinggi menghasilkan graf lebih berkualitas, tetapi memakan waktu indexing lebih lama.

efSearch (hnsw_ef): Ukuran daftar kandidat saat query dijalankan. Nilai lebih besar meningkatkan akurasi pencarian dengan konsekuensi latensi lebih tinggi

Penggunaan Umum
HNSW banyak dipakai pada pencarian semantik, sistem rekomendasi, pencarian kemiripan gambar, dan RAG melalu pustaka seperti Faiss dan hnswlib, serta basis data vektor seperti Milvus,QDrant,Redis dan pgvector.
