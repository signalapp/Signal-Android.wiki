Below is the schema of the `sms` and `mms` tables in `messages.db`.

```sql
CREATE TABLE sms (
    _id integer PRIMARY KEY,
    thread_id INTEGER,
    address TEXT,
    address_device_id INTEGER DEFAULT 1,
    person INTEGER,
    date INTEGER,
    date_sent INTEGER,
    protocol INTEGER,
    read INTEGER DEFAULT 0,
    status INTEGER DEFAULT -1,
    type INTEGER,
    reply_path_present INTEGER,
    delivery_receipt_count INTEGER DEFAULT 0,
    subject TEXT,
    body TEXT,
    mismatched_identities TEXT DEFAULT NULL,
    service_center TEXT,
    subscription_id INTEGER DEFAULT -1,
    expires_in INTEGER DEFAULT 0,
    expire_started INTEGER DEFAULT 0
);
CREATE INDEX sms_thread_id_index ON sms (thread_id);
CREATE INDEX sms_read_index ON sms (read);
CREATE INDEX sms_read_and_thread_id_index ON sms(read,thread_id);
CREATE INDEX sms_type_index ON sms (type);
CREATE INDEX sms_date_sent_index ON sms (date_sent);
CREATE INDEX sms_thread_date_index ON sms (thread_id, date);

CREATE TABLE mms (
    _id INTEGER PRIMARY KEY,
    thread_id INTEGER,
    date INTEGER,
    date_received INTEGER,
    msg_box INTEGER,
    read INTEGER DEFAULT 0,
    m_id TEXT,
    sub TEXT,
    sub_cs INTEGER,
    body TEXT,
    part_count INTEGER,
    ct_t TEXT,
    ct_l TEXT,
    address TEXT,
    address_device_id INTEGER,
    exp INTEGER,
    m_cls TEXT,
    m_type INTEGER,
    v INTEGER,
    m_size INTEGER,
    pri INTEGER,
    rr INTEGER,
    rpt_a INTEGER,
    resp_st INTEGER,
    st INTEGER,
    tr_id TEXT,
    retr_st INTEGER,
    retr_txt TEXT,
    retr_txt_cs INTEGER,
    read_status INTEGER,
    ct_cls INTEGER,
    resp_txt TEXT,
    d_tm INTEGER,
    delivery_receipt_count INTEGER DEFAULT 0,
    mismatched_identities TEXT DEFAULT NULL,
    network_failures TEXT DEFAULT NULL,
    d_rpt INTEGER,
    subscription_id INTEGER DEFAULT -1,
    expires_in INTEGER DEFAULT 0,
    expire_started INTEGER DEFAULT 0
);
CREATE INDEX mms_thread_id_index ON mms (thread_id);
CREATE INDEX mms_read_index ON mms (read);
CREATE INDEX mms_read_and_thread_id_index ON mms(read,thread_id);
CREATE INDEX mms_message_box_index ON mms (msg_box);
CREATE INDEX mms_date_sent_index ON mms (date);
CREATE INDEX mms_thread_date_index ON mms (thread_id, date_received);
```