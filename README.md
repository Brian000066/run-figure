# RSMA_MoE
RSMA還有MoE 太酷啦
d_km = link_distance / 1000.0

d0_km, d1_km = 0.01, 0.05

gain_db = -140.7 - 35.0 * math.log10(d_km)

if d_km <= d0_km:
    gain_db += 20.0 * math.log10(d_km / d0_km)
if d_km <= d1_km:
    gain_db += 15.0 * math.log10(d_km / d1_km)
    
path_loss_db = -gain_db
shadowing_db = rng.gauss(0.0, 8.0)
