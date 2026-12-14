pm10-homework
Список студентов 
 <table className="students-table">
        <thead>
          <tr><th>№</th><th>Фамилия</th><th>Имя</th><th>Email</th></tr> 
      { id: 1, firstName: 'Иван', lastName: 'Иванов', email: 'ivanov@pm10.ru' },
      { id: 2, firstName: 'Петр', lastName: 'Петров', email: 'petrov@pm10.ru' },
      { id: 3, firstName: 'Анна', lastName: 'Сидорова', email: 'sidorova@pm10.ru' },
      { id: 4, firstName: 'Мария', lastName: 'Кузнецова', email: 'kuznetsova@pm10.ru' },
      { id: 5, firstName: 'Алексей', lastName: 'Смирнов', email: 'smirnov@pm10.ru' },
      
.students-list { background: white; padding: 30px; border-radius: 8px; box-shadow: 0 2px 8px rgba(0,0,0,0.1); }
.students-table { width: 100%; border-collapse: collapse; margin-top: 20px; }
.students-table th, .students-table td { padding: 12px 15px; text-align: left; border-bottom: 1px solid #e0e0e0; }
.students-table th { background: #f5f7fa; font-weight: 600; color: #555; }
.students-table tr:hover { background: #f9f9f9; }
