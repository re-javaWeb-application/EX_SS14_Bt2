# Medicine Entity ORM

## Phan 1 - Phan tich

Hibernate bat buoc moi entity phai co `@Id` vi ORM can mot khoa chinh de dinh danh duy nhat tung dong trong bang. Khoa chinh giup Hibernate quan ly trang thai object trong persistence context, thuc hien cac thao tac truy van, cap nhat, xoa va phan biet object nay voi object khac. Neu entity khong co `@Id`, Hibernate khong biet cot nao la dinh danh nen se bao loi `No identifier specified for entity`.

Mac dinh, ten bang co the duoc suy ra tu ten class Java. De cau hinh ten bang trong database khac voi ten class, dung annotation `@Table(name = "...")` tren entity. Trong bai nay class Java la `Medicine`, con bang trong database theo quy dinh la `medicines`, nen khai bao:

```java
@Entity
@Table(name = "medicines")
public class Medicine {
}
```

## Phan 2 - Thuc thi

Entity `Medicine` da duoc tao tai `src/main/java/com/re/bt2/entity/Medicine.java` voi cac cau hinh ORM chinh:

- `@Entity` de danh dau class la entity.
- `@Table(name = "medicines")` de map toi bang `medicines`.
- `@Id` de khai bao khoa chinh.
- `@GeneratedValue(strategy = GenerationType.IDENTITY)` de database tu sinh ma thuoc.
- `@Column` de cau hinh cac cot `name` va `unit`.
"# EX_SS14_Bt2" 
