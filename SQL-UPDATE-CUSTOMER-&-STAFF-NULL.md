-------------CHECK customer_id IS NULL--------------------------------
SELECT i.* FROM db_promotion.invoice_data i
LEFT JOIN customer c ON i.customer_code = c.customer_code
where i.customer_id is null and i.customer_code is not null;

update db_promotion.invoice_data i
LEFT JOIN customer c ON i.customer_code = c.customer_code
SET i.customer_id = c.id
where i.customer_id is null and i.customer_code is not null


-------------CHECK customer_id_level1 IS NULL--------------------------------
SELECT c.id, i.* FROM db_promotion.invoice_data i
LEFT JOIN customer c ON i.customer_code_level1 = c.customer_code
where i.customer_id_level1 is null and i.customer_code_level1 is not null;

update db_promotion.invoice_data i
LEFT JOIN customer c ON i.customer_code_level1 = c.customer_code
SET i.customer_id_level1 = c.id
where i.customer_id_level1 is null and i.customer_code_level1 is not null;

-------------CHECK staff_id IS NULL--------------------------------
SELECT c.id, i.* FROM db_promotion.invoice_data i
LEFT JOIN db_promotion.user c ON i.staff_name = c.user_name
where i.staff_id is null and i.staff_name is not null;

update db_promotion.invoice_data i
LEFT JOIN db_promotion.user c ON i.staff_name = c.user_name
SET i.staff_id = c.id
where i.staff_id is null and i.staff_name is not null;