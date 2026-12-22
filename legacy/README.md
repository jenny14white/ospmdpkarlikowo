# Archiwum nieużywanych ekranów wyposażenia

W `equipment/` zachowano oryginalne wersje czterech ekranów i odpowiadających im plików CSS. Nie były importowane przez aktualnie używany ekran `src/pages/equipment/Equipment.tsx` i odwoływały się do metod oraz typów, których brak w aktualnym module wyposażenia. Nie należy przenosić ich z powrotem do `src` bez uprzedniego dostosowania do aktualnego modelu danych i interfejsu `useEquipment`.
