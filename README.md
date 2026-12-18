# Hartree em 2D

**Método de Hartree para duas partículas: interações elétron–elétron e elétron–buraco.**  

---

## Resultados

### Distribuições e potenciais

<p align="center">
  <img width="760" alt="Distribuição espacial em configuração diagonal" src="https://github.com/user-attachments/assets/a27a5866-a6df-4e77-bd38-8eac92572ccf" />
</p>

<p align="center">
  <img width="850" alt="Potenciais efetivos e de Hartree" src="https://github.com/user-attachments/assets/b9661063-6e15-4a3d-9663-c9c64a1b9040" />
</p>

<p align="center">
  <img width="520" alt="Densidades para diferentes massas do buraco" src="https://github.com/user-attachments/assets/7e7eaef8-8c16-476c-9a7d-524442ba8c4a" />
</p>

<p align="center">
  <img width="760" alt="Densidades do par elétron–buraco sem confinamento externo" src="https://github.com/user-attachments/assets/9fac274e-9ed1-469c-a56d-029793564f67" />
  <br />
  <sub>Localização numérica dentro da caixa; este resultado, isoladamente, não demonstra um estado ligado no plano infinito.</sub>
</p>

### Dependência das condições iniciais

<p align="center">
  <img width="48%" alt="Chutes iniciais ao longo do eixo x" src="https://github.com/user-attachments/assets/aa8ce0f4-65ef-4fe7-98d7-b3d1bc8c184b" />
  <img width="48%" alt="Chutes iniciais ao longo do eixo y" src="https://github.com/user-attachments/assets/76f35201-c6d1-47bb-b15e-713dea12dd21" />
</p>

<p align="center">
  <img width="48%" alt="Chutes iniciais em configuração diagonal" src="https://github.com/user-attachments/assets/7cbd9e4d-e42c-4d06-be92-39fc4570d421" />
  <img width="48%" alt="Chutes iniciais coincidentes na origem" src="https://github.com/user-attachments/assets/06ed7c11-57fa-4938-b56f-6129b7d25ad0" />
</p>

---

<sub>Implementação numérica por diferenças finitas, Hamiltonianos esparsos e convolução via FFT. Os resultados estão sujeitos às limitações da aproximação de Hartree, que não inclui troca nem correlação explícita.</sub>
