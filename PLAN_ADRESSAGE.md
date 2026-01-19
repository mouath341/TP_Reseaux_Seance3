\# Plan d'Adressage IP - CyberTech Solutions



\*\*Réseau Global :\*\* 10.10.0.0/16



\## 1. Site Paris HQ (50 utilisateurs)

\*\*Bloc alloué :\*\* 10.10.0.0/24



| VLAN | Nom | Masque | Réseau | Plage IP |

| :--- | :--- | :--- | :--- | :--- |

| 10 | Utilisateurs | /26 | 10.10.0.0 | .1 - .62 |

| 20 | Voix (VoIP) | /26 | 10.10.0.64 | .65 - .126 |

| 30 | Guest (Invités) | /27 | 10.10.0.128 | .129 - .158 |

| 40 | Serveurs | /28 | 10.10.0.160 | .161 - .174 |

| 50 | Management | /29 | 10.10.0.176 | .177 - .182 |

| 99 | DMZ | /29 | 10.10.0.184 | .185 - .190 |



\## 2. Site Lyon R\&D (30 utilisateurs)

\*\*Bloc alloué :\*\* 10.10.1.0/24



| VLAN | Nom | Masque | Réseau | Plage IP |

| :--- | :--- | :--- | :--- | :--- |

| 10 | Utilisateurs | /26 | 10.10.1.0 | .1 - .62 |

| 40 | Serveurs R\&D | /28 | 10.10.1.64 | .65 - .78 |

| 50 | Management | /29 | 10.10.1.80 | .81 - .86 |



\## 3. Site Marseille Support (20 utilisateurs)

\*\*Bloc alloué :\*\* 10.10.2.0/24



| VLAN | Nom | Masque | Réseau | Plage IP |

| :--- | :--- | :--- | :--- | :--- |

| 10 | Utilisateurs | /27 | 10.10.2.0 | .1 - .30 |

| 50 | Management | /29 | 10.10.2.32 | .33 - .38 |



\## 4. Liaisons WAN (Inter-sites)

| Liaison | Masque | Réseau | IPs Routeurs |

| :--- | :--- | :--- | :--- |

| Paris <-> Lyon | /30 | 10.10.255.0 | .1 et .2 |

| Paris <-> Marseille | /30 | 10.10.255.4 | .5 et .6 |

