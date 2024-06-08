I don't know where else to put this. So I'm gonna put it here. 

I don't even know what that gdal is and why is it a dependency, but I tried to install the `leaflet` package for CRAN R. I have a separate R environment for it. It's been working fine otherwise. 


```|➜ mamba install gdal

Looking for: ['gdal']

warning  libmamba Cache file "/home/theb/miniforge3/pkgs/cache/497deca9.json" was modified by another program
warning  libmamba Cache file "/home/theb/miniforge3/pkgs/cache/09cdf8bf.json" was modified by another program
conda-forge/noarch                                  14.9MB @   5.7MB/s  2.7s
conda-forge/linux-64                                35.1MB @   9.1MB/s  3.9s

Pinned packages:
  - python 3.12.*


warning  libmamba Added empty dependency for problem type SOLVER_RULE_UPDATE
Could not solve for environment specs
The following packages are incompatible
├─ gdal is installable with the potential options
│  ├─ gdal [3.6.4|3.7.2] would require
│  │  ├─ libgdal [3.6.4 h4a9e2c2_20|3.7.2 h6238fc3_5], which requires
│  │  │  └─ libpq >=16.0,<17.0a0  with the potential options
│  │  │     ├─ libpq 16.0 would require
│  │  │     │  └─ openssl >=3.1.3,<3.2.0a0 , which can be installed;
│  │  │     ├─ libpq 16.1 would require
│  │  │     │  └─ openssl >=3.2.0,<4.0a0 , which conflicts with any installable versions previously reported;
│  │  │     ├─ libpq 16.1 would require
│  │  │     │  └─ openssl >=3.1.4,<3.2.0a0 , which can be installed;
│  │  │     ├─ libpq 16.2 would require
│  │  │     │  └─ openssl >=3.2.1,<4.0a0 , which conflicts with any installable versions previously reported;
│  │  │     └─ libpq 16.3, which can be installed;
│  │  └─ python >=3.12,<3.13.0a0  with the potential options
│  │     ├─ python 3.12.0 would require
│  │     │  └─ openssl >=3.1.3,<4.0a0  with the potential options
│  │     │     ├─ openssl 3.1.3, which can be installed;
│  │     │     ├─ openssl [3.1.4|3.1.5|3.1.6], which can be installed;
│  │     │     ├─ openssl [3.3.0|3.3.1] conflicts with any installable versions previously reported;
│  │     │     ├─ openssl 3.2.0 conflicts with any installable versions previously reported;
│  │     │     └─ openssl [3.2.1|3.2.2] conflicts with any installable versions previously reported;
│  │     ├─ python [3.12.2|3.12.3] would require
│  │     │  └─ openssl >=3.2.1,<4.0a0 , which conflicts with any installable versions previously reported;
│  │     └─ python 3.12.1 would require
│  │        └─ openssl >=3.2.0,<4.0a0 , which conflicts with any installable versions previously reported;
│  ├─ gdal [2.4.1|2.4.2|...|3.0.4] would require
│  │  └─ python >=2.7,<2.8.0a0 , which can be installed;
│  ├─ gdal [2.4.1|2.4.2|...|3.3.2] would require
│  │  └─ python >=3.6,<3.7.0a0 , which can be installed;
│  ├─ gdal [2.4.1|2.4.2|...|3.5.2] would require
│  │  └─ python >=3.7,<3.8.0a0 , which can be installed;
│  ├─ gdal [2.4.3|2.4.4|...|3.9.0] would require
│  │  └─ python >=3.8,<3.9.0a0 , which can be installed;
│  ├─ gdal [3.1.3|3.1.4|...|3.9.0] would require
│  │  └─ python >=3.9,<3.10.0a0 , which can be installed;
│  ├─ gdal [3.3.3|3.4.0|...|3.9.0] would require
│  │  └─ python >=3.10,<3.11.0a0 , which can be installed;
│  ├─ gdal [3.5.2|3.5.3|...|3.9.0] would require
│  │  └─ python >=3.11,<3.12.0a0 , which can be installed;
│  ├─ gdal [3.6.4|3.7.2] would require
│  │  ├─ libgdal [3.6.4 h4779e86_21|3.7.2 h70e338c_6], which requires
│  │  │  ├─ libcurl >=8.4.0,<9.0a0  with the potential options
│  │  │  │  ├─ libcurl 8.4.0 would require
│  │  │  │  │  └─ openssl >=3.1.3,<4.0a0  with the potential options
│  │  │  │  │     ├─ openssl 3.1.3, which can be installed;
│  │  │  │  │     ├─ openssl [3.1.4|3.1.5|3.1.6], which can be installed;
│  │  │  │  │     ├─ openssl [3.3.0|3.3.1] conflicts with any installable versions previously reported;
│  │  │  │  │     ├─ openssl 3.2.0 conflicts with any installable versions previously reported;
│  │  │  │  │     └─ openssl [3.2.1|3.2.2] conflicts with any installable versions previously reported;
│  │  │  │  ├─ libcurl 8.8.0 would require
│  │  │  │  │  └─ openssl >=3.3.0,<4.0a0 , which conflicts with any installable versions previously reported;
│  │  │  │  ├─ libcurl 8.5.0 would require
│  │  │  │  │  └─ openssl >=3.2.0,<4.0a0 , which conflicts with any installable versions previously reported;
│  │  │  │  └─ libcurl [8.6.0|8.7.1] would require
│  │  │  │     └─ openssl >=3.2.1,<4.0a0 , which conflicts with any installable versions previously reported;
│  │  │  ├─ libjpeg-turbo >=3.0.0,<4.0a0 , which can be installed;
│  │  │  ├─ libpq >=16.0,<17.0a0  with the potential options
│  │  │  │  ├─ libpq 16.0, which can be installed (as previously explained);
│  │  │  │  ├─ libpq 16.1, which cannot be installed (as previously explained);
│  │  │  │  ├─ libpq 16.1, which can be installed (as previously explained);
│  │  │  │  ├─ libpq 16.2, which cannot be installed (as previously explained);
│  │  │  │  └─ libpq 16.3, which can be installed;
│  │  │  ├─ pcre2 >=10.40,<10.41.0a0 , which can be installed;
│  │  │  └─ postgresql with the potential options
│  │  │     ├─ postgresql [10.2|10.3|...|9.6.9] would require
│  │  │     │  └─ libuuid 1.0.* , which does not exist (perhaps a missing channel);
│  │  │     ├─ postgresql [10.5|11.2|...|12.1] would require
│  │  │     │  └─ openssl >=1.1.1a,<1.1.2a  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1a|1.1.1b|1.1.1c], which can be installed;
│  │  │     │     ├─ openssl [1.1.1d|1.1.1e], which can be installed;
│  │  │     │     ├─ openssl 1.1.1f, which can be installed;
│  │  │     │     ├─ openssl 1.1.1g, which can be installed;
│  │  │     │     ├─ openssl 1.1.1h, which can be installed;
│  │  │     │     ├─ openssl 1.1.1i, which can be installed;
│  │  │     │     ├─ openssl 1.1.1j, which can be installed;
│  │  │     │     ├─ openssl 1.1.1k, which can be installed;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     └─ openssl 1.1.1n, which can be installed;
│  │  │     ├─ postgresql 10.6 would require
│  │  │     │  └─ openssl >=1.0.2p,<1.0.3a , which can be installed;
│  │  │     ├─ postgresql 12.2 would require
│  │  │     │  └─ openssl >=1.1.1f,<1.1.2a  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1f, which can be installed;
│  │  │     │     ├─ openssl 1.1.1g, which can be installed;
│  │  │     │     ├─ openssl 1.1.1h, which can be installed;
│  │  │     │     ├─ openssl 1.1.1i, which can be installed;
│  │  │     │     ├─ openssl 1.1.1j, which can be installed;
│  │  │     │     ├─ openssl 1.1.1k, which can be installed;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     └─ openssl 1.1.1n, which can be installed;
│  │  │     ├─ postgresql 12.2 would require
│  │  │     │  └─ openssl >=1.1.1d,<1.1.2a  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1d|1.1.1e], which can be installed;
│  │  │     │     ├─ openssl 1.1.1f, which can be installed;
│  │  │     │     ├─ openssl 1.1.1g, which can be installed;
│  │  │     │     ├─ openssl 1.1.1h, which can be installed;
│  │  │     │     ├─ openssl 1.1.1i, which can be installed;
│  │  │     │     ├─ openssl 1.1.1j, which can be installed;
│  │  │     │     ├─ openssl 1.1.1k, which can be installed;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     └─ openssl 1.1.1n, which can be installed;
│  │  │     ├─ postgresql 12.3 would require
│  │  │     │  └─ openssl >=1.1.1h,<1.1.2a  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1h, which can be installed;
│  │  │     │     ├─ openssl 1.1.1i, which can be installed;
│  │  │     │     ├─ openssl 1.1.1j, which can be installed;
│  │  │     │     ├─ openssl 1.1.1k, which can be installed;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     └─ openssl 1.1.1n, which can be installed;
│  │  │     ├─ postgresql 12.3 would require
│  │  │     │  └─ openssl >=1.1.1g,<1.1.2a  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1g, which can be installed;
│  │  │     │     ├─ openssl 1.1.1h, which can be installed;
│  │  │     │     ├─ openssl 1.1.1i, which can be installed;
│  │  │     │     ├─ openssl 1.1.1j, which can be installed;
│  │  │     │     ├─ openssl 1.1.1k, which can be installed;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     └─ openssl 1.1.1n, which can be installed;
│  │  │     ├─ postgresql 13.1 would require
│  │  │     │  └─ openssl >=1.1.1i,<1.1.2a  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1i, which can be installed;
│  │  │     │     ├─ openssl 1.1.1j, which can be installed;
│  │  │     │     ├─ openssl 1.1.1k, which can be installed;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     └─ openssl 1.1.1n, which can be installed;
│  │  │     ├─ postgresql 13.1 would require
│  │  │     │  └─ openssl >=1.1.1j,<1.1.2a  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1j, which can be installed;
│  │  │     │     ├─ openssl 1.1.1k, which can be installed;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     └─ openssl 1.1.1n, which can be installed;
│  │  │     ├─ postgresql [13.2|13.3] would require
│  │  │     │  └─ openssl >=1.1.1k,<1.1.2a  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1k, which can be installed;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     └─ openssl 1.1.1n, which can be installed;
│  │  │     ├─ postgresql [13.3|13.5|14.1|14.2] would require
│  │  │     │  └─ openssl >=1.1.1l,<1.1.2a  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     └─ openssl 1.1.1n, which can be installed;
│  │  │     ├─ postgresql [13.5|14.1|14.2] would require
│  │  │     │  └─ libpq [13.5 h676c864_1|14.1 h676c864_1|14.2 h676c864_0], which requires
│  │  │     │     └─ openssl >=3.0.0,<3.2.0a0 , which can be installed;
│  │  │     ├─ postgresql [13.8|14.5] would require
│  │  │     │  └─ libpq [13.8 he2d8382_0|14.5 he2d8382_0|14.5 he2d8382_1], which requires
│  │  │     │     └─ openssl >=3.0.5,<3.2.0a0 , which can be installed;
│  │  │     ├─ postgresql [13.8|14.5] would require
│  │  │     │  └─ openssl >=1.1.1q,<1.1.2a , which conflicts with any installable versions previously reported;
│  │  │     ├─ postgresql [14.3|14.4] would require
│  │  │     │  └─ libpq [14.3 he2d8382_0|14.4 he2d8382_0], which requires
│  │  │     │     └─ openssl >=3.0.3,<3.2.0a0 , which can be installed;
│  │  │     ├─ postgresql [14.3|14.4] would require
│  │  │     │  └─ openssl >=1.1.1o,<1.1.2a , which conflicts with any installable versions previously reported;
│  │  │     ├─ postgresql [9.5.3|9.5.4|9.6.3] would require
│  │  │     │  └─ openssl 1.0.* , which can be installed;
│  │  │     ├─ postgresql 9.5.3 would require
│  │  │     │  └─ python 2.7* , which can be installed;
│  │  │     ├─ postgresql 9.5.3 would require
│  │  │     │  └─ python 3.4* , which can be installed;
│  │  │     ├─ postgresql 9.5.3 would require
│  │  │     │  └─ python 3.5* , which can be installed;
│  │  │     ├─ postgresql [14.5|15.0|15.1] would require
│  │  │     │  └─ libpq [14.5 h52d0468_3|14.5 h67c24c5_2|...|15.1 he2d8382_0], which requires
│  │  │     │     └─ openssl >=3.0.7,<3.2.0a0 , which can be installed;
│  │  │     ├─ postgresql [14.5|15.0|15.1] would require
│  │  │     │  └─ openssl >=1.1.1s,<1.1.2a , which conflicts with any installable versions previously reported;
│  │  │     ├─ postgresql [14.5|15.3] would require
│  │  │     │  └─ libpq [14.5 hfc447b1_7|15.3 hfc447b1_2], which requires
│  │  │     │     └─ openssl >=3.1.1,<3.2.0a0 , which can be installed;
│  │  │     ├─ postgresql [14.5|15.3] would require
│  │  │     │  └─ libpq [14.5 hbcd7760_6|15.3 hbcd7760_0|15.3 hbcd7760_1], which requires
│  │  │     │     └─ openssl >=3.1.0,<3.2.0a0 , which can be installed;
│  │  │     ├─ postgresql 15.2 would require
│  │  │     │  └─ libpq 15.2 hb675445_0, which requires
│  │  │     │     └─ openssl >=3.0.8,<3.2.0a0 , which can be installed;
│  │  │     ├─ postgresql [15.4|15.5|...|16.2] would require
│  │  │     │  └─ libxml2 [>=2.11.6,<2.12.0a0 |>=2.11.6,<3.0.0a0 |...|>=2.12.6,<3.0a0 ], which requires
│  │  │     │     └─ icu >=73.2,<74.0a0 , which can be installed;
│  │  │     ├─ postgresql 15.4 would require
│  │  │     │  └─ libpq 15.4 hfc447b1_0, which requires
│  │  │     │     └─ openssl >=3.1.2,<3.2.0a0 , which can be installed;
│  │  │     ├─ postgresql [15.4|16.0] would require
│  │  │     │  └─ libpq [15.4 hfc447b1_1|15.4 hfc447b1_2|16.0 hfc447b1_0|16.0 hfc447b1_1] with the potential options
│  │  │     │     ├─ libpq 15.4 would require
│  │  │     │     │  └─ openssl >=3.1.3,<3.2.0a0 , which can be installed;
│  │  │     │     └─ libpq 16.0, which can be installed (as previously explained);
│  │  │     ├─ postgresql 15.4 would require
│  │  │     │  └─ libpq [15.4 hdb747bd_4|15.4 hfc447b1_3], which requires
│  │  │     │     └─ openssl >=3.2.0,<3.2.0a0 , which does not exist (perhaps a missing channel);
│  │  │     ├─ postgresql 16.1 would require
│  │  │     │  └─ openssl <3.2  with the potential options
│  │  │     │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │  │     │     ├─ openssl 3.1.3, which can be installed;
│  │  │     │     ├─ openssl [3.1.4|3.1.5|3.1.6], which can be installed;
│  │  │     │     ├─ openssl 3.1.2, which can be installed;
│  │  │     │     ├─ openssl [1.0.2h|1.0.2k|...|1.0.2o], which can be installed;
│  │  │     │     ├─ openssl [1.0.2p|1.0.2q|1.0.2r|1.0.2t|1.0.2u], which can be installed;
│  │  │     │     ├─ openssl [1.1.1a|1.1.1b|1.1.1c], which can be installed;
│  │  │     │     ├─ openssl [1.1.1d|1.1.1e], which can be installed;
│  │  │     │     ├─ openssl 1.1.1f, which can be installed;
│  │  │     │     ├─ openssl 1.1.1g, which can be installed;
│  │  │     │     ├─ openssl 1.1.1h, which can be installed;
│  │  │     │     ├─ openssl 1.1.1i, which can be installed;
│  │  │     │     ├─ openssl 1.1.1j, which can be installed;
│  │  │     │     ├─ openssl 1.1.1k, which can be installed;
│  │  │     │     ├─ openssl 1.1.1l, which can be installed;
│  │  │     │     ├─ openssl 1.1.1n, which can be installed;
│  │  │     │     ├─ openssl [3.0.0|3.0.2], which can be installed;
│  │  │     │     ├─ openssl [3.0.3|3.0.4], which can be installed;
│  │  │     │     ├─ openssl 3.0.5, which can be installed;
│  │  │     │     ├─ openssl 3.0.7, which can be installed;
│  │  │     │     ├─ openssl [3.0.10|3.0.11|...|3.0.9], which can be installed;
│  │  │     │     ├─ openssl 3.1.0, which can be installed;
│  │  │     │     └─ openssl 3.1.1, which can be installed;
│  │  │     ├─ postgresql 16.1 would require
│  │  │     │  └─ libpq 16.1 hfc447b1_0, which can be installed (as previously explained);
│  │  │     └─ postgresql 16.3 would require
│  │  │        └─ libpq 16.3 ha72fbe1_0, which can be installed;
│  │  └─ libxml2 >=2.11.5,<3.0.0a0  with the potential options
│  │     ├─ libxml2 [2.11.5|2.11.6|...|2.12.7], which can be installed (as previously explained);
│  │     └─ libxml2 2.11.5 would require
│  │        └─ icu >=72.1,<73.0a0 , which conflicts with any installable versions previously reported;
│  ├─ gdal [3.6.4|3.7.2|3.7.3|3.8.0] would require
│  │  └─ libgdal [3.6.4 hb454697_22|3.7.2 h6f3d308_7|...|3.8.0 he94dabd_0], which requires
│  │     ├─ libpq [>=16.0,<17.0a0 |>=16.1,<17.0a0 ] with the potential options
│  │     │  ├─ libpq 16.0, which can be installed (as previously explained);
│  │     │  ├─ libpq 16.1, which cannot be installed (as previously explained);
│  │     │  ├─ libpq 16.1, which can be installed (as previously explained);
│  │     │  ├─ libpq 16.2, which cannot be installed (as previously explained);
│  │     │  └─ libpq 16.3, which can be installed;
│  │     ├─ openssl >=3.1.4,<4.0a0  with the potential options
│  │     │  ├─ openssl [3.1.4|3.1.5|3.1.6], which can be installed;
│  │     │  ├─ openssl [3.3.0|3.3.1] conflicts with any installable versions previously reported;
│  │     │  ├─ openssl 3.2.0 conflicts with any installable versions previously reported;
│  │     │  └─ openssl [3.2.1|3.2.2] conflicts with any installable versions previously reported;
│  │     ├─ pcre2 >=10.40,<10.41.0a0 , which can be installed;
│  │     └─ poppler >=23.10.0,<23.11.0a0 , which requires
│  │        ├─ cairo >=1.18.0,<2.0a0 , which requires
│  │        │  └─ icu >=73.2,<74.0a0 , which can be installed;
│  │        ├─ libcurl >=8.4.0,<9.0a0  with the potential options
│  │        │  ├─ libcurl 8.4.0, which can be installed (as previously explained);
│  │        │  ├─ libcurl 8.8.0, which cannot be installed (as previously explained);
│  │        │  ├─ libcurl 8.5.0, which cannot be installed (as previously explained);
│  │        │  └─ libcurl [8.6.0|8.7.1], which cannot be installed (as previously explained);
│  │        └─ libjpeg-turbo >=3.0.0,<4.0a0 , which can be installed;
│  ├─ gdal [3.7.3|3.8.0|3.8.1|3.8.2|3.8.3] would require
│  │  ├─ libgdal [3.7.3 h056894e_12|3.7.3 h11296eb_8|...|3.8.3 hcd1fc54_0], which requires
│  │  │  ├─ libcurl >=8.5.0,<9.0a0 , which cannot be installed (as previously explained);
│  │  │  ├─ libpq >=16.1,<17.0a0  with the potential options
│  │  │  │  ├─ libpq 16.1, which cannot be installed (as previously explained);
│  │  │  │  ├─ libpq 16.1, which can be installed (as previously explained);
│  │  │  │  ├─ libpq 16.2, which cannot be installed (as previously explained);
│  │  │  │  └─ libpq 16.3, which can be installed;
│  │  │  └─ pcre2 >=10.42,<10.43.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ openssl [>=3.2.0,<4.0a0 |>=3.2.1,<4.0a0 ], which conflicts with any installable versions previously reported;
│  ├─ gdal [3.7.3|3.8.3|3.8.4] would require
│  │  ├─ libgdal [3.7.3 h19bedfc_15|3.7.3 h19bedfc_16|3.8.3 h9323651_3|3.8.4 h9323651_0], which requires
│  │  │  ├─ libpq >=16.2,<17.0a0  with the potential options
│  │  │  │  ├─ libpq 16.2, which cannot be installed (as previously explained);
│  │  │  │  └─ libpq 16.3, which can be installed;
│  │  │  └─ pcre2 >=10.42,<10.43.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ openssl >=3.2.1,<4.0a0 , which conflicts with any installable versions previously reported;
│  ├─ gdal [3.7.3|3.8.4|3.8.5] would require
│  │  ├─ libgdal [3.7.3 h057d65f_20|3.7.3 h1ddfacc_21|...|3.8.5 hf9625ee_2], which requires
│  │  │  ├─ libpq >=16.2,<17.0a0  with the potential options
│  │  │  │  ├─ libpq 16.2, which cannot be installed (as previously explained);
│  │  │  │  └─ libpq 16.3, which can be installed;
│  │  │  └─ pcre2 >=10.43,<10.44.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ openssl >=3.2.1,<4.0a0 , which conflicts with any installable versions previously reported;
│  ├─ gdal [3.7.3|3.8.0] would require
│  │  └─ libgdal [3.7.3 he5b8fdc_4|3.8.0 h0a992f2_1], which requires
│  │     ├─ libjpeg-turbo >=3.0.0,<4.0a0 , which can be installed;
│  │     ├─ libpq >=16.1,<17.0a0  with the potential options
│  │     │  ├─ libpq 16.1, which cannot be installed (as previously explained);
│  │     │  ├─ libpq 16.1, which can be installed (as previously explained);
│  │     │  ├─ libpq 16.2, which cannot be installed (as previously explained);
│  │     │  └─ libpq 16.3, which can be installed;
│  │     ├─ openssl >=3.1.4,<4.0a0  with the potential options
│  │     │  ├─ openssl [3.1.4|3.1.5|3.1.6], which can be installed;
│  │     │  ├─ openssl [3.3.0|3.3.1] conflicts with any installable versions previously reported;
│  │     │  ├─ openssl 3.2.0 conflicts with any installable versions previously reported;
│  │     │  └─ openssl [3.2.1|3.2.2] conflicts with any installable versions previously reported;
│  │     ├─ pcre2 >=10.40,<10.41.0a0 , which can be installed;
│  │     └─ poppler >=23.11.0,<23.12.0a0 , which requires
│  │        ├─ cairo >=1.18.0,<2.0a0 , which can be installed (as previously explained);
│  │        └─ libjpeg-turbo >=3.0.0,<4.0a0 , which can be installed;
│  ├─ gdal [3.7.3|3.8.5|3.9.0] would require
│  │  └─ libgdal [3.7.3 h80298fc_24|3.7.3 hd6c9242_25|...|3.9.0 hf9625ee_1], which requires
│  │     └─ libpq >=16.3,<17.0a0 , which can be installed;
│  └─ gdal 3.8.0 would require
│     └─ libgdal 3.8.0 h0a992f2_2, which requires
│        ├─ libpq >=16.1,<17.0a0  with the potential options
│        │  ├─ libpq 16.1, which cannot be installed (as previously explained);
│        │  ├─ libpq 16.1, which can be installed (as previously explained);
│        │  ├─ libpq 16.2, which cannot be installed (as previously explained);
│        │  └─ libpq 16.3, which can be installed;
│        └─ openssl >=3.1.4,<4.0a0  with the potential options
│           ├─ openssl [3.1.4|3.1.5|3.1.6], which can be installed;
│           ├─ openssl [3.3.0|3.3.1] conflicts with any installable versions previously reported;
│           ├─ openssl 3.2.0 conflicts with any installable versions previously reported;
│           └─ openssl [3.2.1|3.2.2] conflicts with any installable versions previously reported;
├─ qt-main is installable with the potential options
│  ├─ qt-main 5.15.8 would require
│  │  ├─ alsa-lib >=1.2.10,<1.3.0.0a0 , which can be installed;
│  │  ├─ libjpeg-turbo >=2.1.5.1,<3.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ libpq >=15.4,<16.0a0  but there are no viable options
│  │     ├─ libpq 15.7 would require
│  │     │  └─ openssl >=3.3.0,<4.0a0 , which conflicts with any installable versions previously reported;
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq [15.4|15.5] would require
│  │     │  └─ openssl >=3.2.0,<4.0a0 , which conflicts with any installable versions previously reported;
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     └─ libpq 15.6 would require
│  │        └─ openssl >=3.2.1,<4.0a0 , which conflicts with any installable versions previously reported;
│  ├─ qt-main 5.15.2 would require
│  │  └─ openssl >=1.1.1l,<1.1.2a  with the potential options
│  │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │     ├─ openssl 1.1.1l, which can be installed;
│  │     └─ openssl 1.1.1n, which can be installed;
│  ├─ qt-main 5.15.3 would require
│  │  ├─ icu >=70.1,<71.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ openssl >=1.1.1n,<1.1.2a  with the potential options
│  │     ├─ openssl 1.1.1o conflicts with any installable versions previously reported;
│  │     ├─ openssl 1.1.1p conflicts with any installable versions previously reported;
│  │     ├─ openssl 1.1.1q conflicts with any installable versions previously reported;
│  │     ├─ openssl [1.1.1s|1.1.1t|1.1.1u|1.1.1v|1.1.1w] conflicts with any installable versions previously reported;
│  │     └─ openssl 1.1.1n, which can be installed;
│  ├─ qt-main [5.15.3|5.15.4] would require
│  │  ├─ icu >=70.1,<71.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ openssl >=1.1.1o,<1.1.2a , which conflicts with any installable versions previously reported;
│  ├─ qt-main 5.15.6 would require
│  │  ├─ icu >=70.1,<71.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ openssl >=1.1.1q,<1.1.2a , which conflicts with any installable versions previously reported;
│  ├─ qt-main 5.15.6 would require
│  │  ├─ icu >=70.1,<71.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ openssl >=1.1.1s,<1.1.2a , which conflicts with any installable versions previously reported;
│  ├─ qt-main 5.15.6 would require
│  │  ├─ alsa-lib >=1.2.8,<1.2.9.0a0 , which conflicts with any installable versions previously reported;
│  │  ├─ icu >=70.1,<71.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ libpq >=15.1,<16.0a0  with the potential options
│  │     ├─ libpq 15.7, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq [15.4|15.5], which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.6, which cannot be installed (as previously explained);
│  │     ├─ libpq [14.5|15.0|15.1], which cannot be installed (as previously explained);
│  │     ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
│  │     ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
│  │     ├─ libpq 15.2, which can be installed (as previously explained);
│  │     └─ libpq 15.1 would require
│  │        └─ openssl >=1.1.1s,<1.1.2a , which conflicts with any installable versions previously reported;
│  ├─ qt-main 5.15.8 would require
│  │  ├─ alsa-lib >=1.2.8,<1.2.9.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ icu >=72.1,<73.0a0 , which conflicts with any installable versions previously reported;
│  ├─ qt-main 5.15.8 would require
│  │  └─ libglib >=2.80.0,<3.0a0 , which requires
│  │     └─ pcre2 >=10.43,<10.44.0a0 , which conflicts with any installable versions previously reported;
│  ├─ qt-main 5.15.8 would require
│  │  └─ libglib >=2.78.3,<3.0a0  but there are no viable options
│  │     ├─ libglib [2.78.3|2.78.4] would require
│  │     │  └─ pcre2 >=10.42,<10.43.0a0 , which conflicts with any installable versions previously reported;
│  │     └─ libglib [2.78.4|2.80.0|2.80.1|2.80.2], which cannot be installed (as previously explained);
│  ├─ qt-main 5.15.8 would require
│  │  ├─ alsa-lib >=1.2.8,<1.2.9.0a0 , which conflicts with any installable versions previously reported;
│  │  ├─ harfbuzz >=6.0.0,<7.0a0  but there are no viable options
│  │  │  ├─ harfbuzz 6.0.0 would require
│  │  │  │  └─ icu >=72.1,<73.0a0 , which conflicts with any installable versions previously reported;
│  │  │  └─ harfbuzz 6.0.0 would require
│  │  │     └─ icu >=70.1,<71.0a0 , which conflicts with any installable versions previously reported;
│  │  ├─ icu >=70.1,<71.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ libpq >=15.1,<16.0a0  with the potential options
│  │     ├─ libpq 15.7, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq [15.4|15.5], which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.6, which cannot be installed (as previously explained);
│  │     ├─ libpq [14.5|15.0|15.1], which cannot be installed (as previously explained);
│  │     ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
│  │     ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
│  │     ├─ libpq 15.2, which can be installed (as previously explained);
│  │     └─ libpq 15.1, which cannot be installed (as previously explained);
│  ├─ qt-main 5.15.8 would require
│  │  ├─ alsa-lib >=1.2.8,<1.2.9.0a0 , which conflicts with any installable versions previously reported;
│  │  ├─ harfbuzz >=6.0.0,<7.0a0 , which cannot be installed (as previously explained);
│  │  ├─ icu >=70.1,<71.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ libpq >=15.2,<16.0a0  with the potential options
│  │     ├─ libpq 15.7, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq [15.4|15.5], which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.4, which cannot be installed (as previously explained);
│  │     ├─ libpq 15.6, which cannot be installed (as previously explained);
│  │     ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
│  │     ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
│  │     └─ libpq 15.2, which can be installed (as previously explained);
│  ├─ qt-main 5.15.8 would require
│  │  ├─ alsa-lib >=1.2.9,<1.2.10.0a0 , which conflicts with any installable versions previously reported;
│  │  └─ icu >=72.1,<73.0a0 , which conflicts with any installable versions previously reported;
│  └─ qt-main 5.15.8 would require
│     └─ libpq >=16.0,<17.0a0  with the potential options
│        ├─ libpq 16.0, which can be installed (as previously explained);
│        ├─ libpq 16.1, which cannot be installed (as previously explained);
│        ├─ libpq 16.1, which can be installed (as previously explained);
│        ├─ libpq 16.2, which cannot be installed (as previously explained);
│        └─ libpq 16.3, which can be installed;
└─ rstudio-desktop is not installable because there are no viable options
   ├─ rstudio-desktop 2022.12.0 would require
   │  └─ libpq >=15.4,<16.0a0 , which cannot be installed (as previously explained);
   ├─ rstudio-desktop [2022.02.2|2022.02.3] would require
   │  ├─ libpq >=14.2,<15.0a0  but there are no viable options
   │  │  ├─ libpq [13.5|14.1|14.2], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.2|14.3] conflicts with any installable versions previously reported;
   │  │  ├─ libpq [14.3|14.4], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.4|14.5] conflicts with any installable versions previously reported;
   │  │  ├─ libpq [13.8|14.5], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.5|15.0|15.1], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
   │  │  └─ libpq [14.5|15.3], which cannot be installed (as previously explained);
   │  ├─ openssl >=1.1.1o,<1.1.2a , which conflicts with any installable versions previously reported;
   │  └─ r-base >=4.0,<4.1.0a0  with the potential options
   │     ├─ r-base 4.0.0 would require
   │     │  └─ pcre2 >=10.34,<10.35.0a0 , which can be installed;
   │     ├─ r-base [4.0.1|4.0.2] would require
   │     │  └─ pcre2 >=10.35,<10.36.0a0 , which can be installed;
   │     ├─ r-base [4.0.3|4.0.5|4.1.0] would require
   │     │  └─ pcre2 >=10.36,<10.37.0a0 , which can be installed;
   │     ├─ r-base [4.0.5|4.1.0|4.1.1|4.1.2|4.1.3] would require
   │     │  └─ pcre2 >=10.37,<10.38.0a0 , which can be installed;
   │     └─ r-base [4.0.5|4.1.3] would require
   │        └─ pcre2 >=10.40,<10.41.0a0 , which can be installed;
   ├─ rstudio-desktop [2022.02.2|2022.02.3] would require
   │  ├─ libpq >=14.2,<15.0a0  but there are no viable options
   │  │  ├─ libpq [13.5|14.1|14.2], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.2|14.3] conflicts with any installable versions previously reported;
   │  │  ├─ libpq [14.3|14.4], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.4|14.5] conflicts with any installable versions previously reported;
   │  │  ├─ libpq [13.8|14.5], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.5|15.0|15.1], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
   │  │  └─ libpq [14.5|15.3], which cannot be installed (as previously explained);
   │  ├─ openssl >=1.1.1o,<1.1.2a , which conflicts with any installable versions previously reported;
   │  └─ r-base >=4.1,<4.2.0a0 , which can be installed (as previously explained);
   ├─ rstudio-desktop 2022.02.3 would require
   │  ├─ libpq >=14.4,<15.0a0  but there are no viable options
   │  │  ├─ libpq [14.3|14.4], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.4|14.5] conflicts with any installable versions previously reported;
   │  │  ├─ libpq [13.8|14.5], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.5|15.0|15.1], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
   │  │  └─ libpq [14.5|15.3], which cannot be installed (as previously explained);
   │  ├─ openssl >=1.1.1p,<1.1.2a , which conflicts with any installable versions previously reported;
   │  └─ r-base >=4.0,<4.1.0a0 , which can be installed (as previously explained);
   ├─ rstudio-desktop 2022.02.3 would require
   │  ├─ libpq >=14.4,<15.0a0  but there are no viable options
   │  │  ├─ libpq [14.3|14.4], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.4|14.5] conflicts with any installable versions previously reported;
   │  │  ├─ libpq [13.8|14.5], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.5|15.0|15.1], which cannot be installed (as previously explained);
   │  │  ├─ libpq [14.5|15.3], which cannot be installed (as previously explained);
   │  │  └─ libpq [14.5|15.3], which cannot be installed (as previously explained);
   │  ├─ openssl >=1.1.1p,<1.1.2a , which conflicts with any installable versions previously reported;
   │  └─ r-base >=4.1,<4.2.0a0 , which can be installed (as previously explained);
   └─ rstudio-desktop [2022.07.1|2022.07.2|2022.12.0] would require
      └─ quarto >=1.1.145,<1.2.0a0 , which does not exist (perhaps a missing channel).
```