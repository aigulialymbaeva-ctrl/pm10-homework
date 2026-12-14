function StudentsList() {
  const [students, setStudents] = useState([]);

  useEffect(() => {
    // Задача 2: Имитация endpoint GET /api/students?group=PM10
    const mockData = [
      { id: 1, firstName: 'Иван', lastName: 'Иванов', email: 'ivanov@pm10.ru' },
      { id: 2, firstName: 'Петр', lastName: 'Петров', email: 'petrov@pm10.ru' },
      { id: 3, firstName: 'Анна', lastName: 'Сидорова', email: 'sidorova@pm10.ru' },
      { id: 4, firstName: 'Мария', lastName: 'Кузнецова', email: 'kuznetsova@pm10.ru' },
      { id: 5, firstName: 'Алексей', lastName: 'Смирнов', email: 'smirnov@pm10.ru' },
