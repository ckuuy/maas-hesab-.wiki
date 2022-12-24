public class Employee {
    String name;
    double salary;
    int workHour;
    int hireYear;





    public Employee(String name, double salary, int workHour, int hireYear) {
        this.name = name;
        this.salary = salary;
        this.workHour = workHour;
        this.hireYear = hireYear;

    }
    public double tax(){
        double tax = 0;
        if(salary>=1000){
            tax = salary*0.03;
        }
        return tax;
    }
    public double bonus(){
        double bonus=0;
        if (workHour>40){
            bonus=(workHour-40)*30;
        }
        return bonus;
    }
    public double raiseSalary(){
        double raise=0;
        if(2021-hireYear<20){
            raise = salary*0.1;
        }
        if(2021-hireYear<10){
            raise=salary*0.05;
        }
        if(2021-hireYear>19){
            raise=salary*0.15;
        }
        return raise;
    }
    public String toString() {
        return
                "İsim :"+ name +
                        "\nNormal Maaş:"+salary +
                        "\nÇalışma Saati:"+workHour +
                        "\nİşe Başlama Yılı:"+hireYear +
                        "\nVergisi:"+tax() +
                        "\nBonus:"+bonus() +
                        "\nMaaş Artışı:"+raiseSalary() +
                        "\nVergi ve Bonus ile Birlikte Maaş:"+(salary-tax()+bonus()) +
                        "\nToplam Maaş:"+(salary+raiseSalary());
    }
}