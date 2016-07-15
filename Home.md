fitdcemri.m performs fitting to estimate DCE MRI parameters for the following models:

# Syntaxis (See fitdcemri.m for details)

## Linear Reference Region Model

`pars = fitdcemri (toi,rr,time,'lsq')`

## Non-Linear Reference Region Model

`pars = fitdcemri (toi,rr,time,x0,lb,ub,'RRM')`

## Linear Tofts Model

`pars = fitdcemri (Ctoi,Cp,time)`

## Non-linear Tofts Model

`pars = fitdcemri (Ctoi,Cp,time,x0,lb,ub,'Tofts')`