# Add an entity

```sql
CREATE OR REPLACE FUNCTION schema.entity_add(prm_token integer, prm_name text)
RETURNS integer
LANGUAGE plpgsql
VOLATILE
AS $$
DECLARE
  ret integer;
BEGIN
  PERFORM login._token_assert(prm_token, '{entity_right}');
  INSERT INTO schema.entity (ent_name) VALUES (prm_name)
    RETURNING ent_id INTO ret;
  RETURN ret;
END;
$$;
COMMENT ON FUNCTION schema.entity_add(prm_token integer, prm_name text) 
IS 'Add a new entity';
```