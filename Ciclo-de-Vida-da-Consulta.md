# Regras de Negócio: Ciclo de Vida da Consulta

O principal fluxo do sistema gira em torno do status de uma consulta. O backend gerencia as seguintes transições de estado para garantir a integridade da agenda:

1. **Agendada:** O paciente ou a recepção marca um horário. O horário fica reservado.
2. **Confirmada (Opcional):** O paciente confirma a presença (via notificação) ou paga a consulta online.
3. **Em Atendimento:** A recepção registra a chegada do paciente na clínica.
4. **Realizada:** O médico finaliza o atendimento.
5. **Cancelada:** A consulta pode ser cancelada pelo paciente (com antecedência) ou pela clínica, liberando o horário na agenda.
6. **Não Compareceu (No-show):** O horário da consulta passou e o paciente não registrou presença na clínica.

*Nota: O backend impede o agendamento em horários já ocupados ou fora da grade de disponibilidade do médico cadastrado.*