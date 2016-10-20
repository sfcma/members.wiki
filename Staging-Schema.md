This is just a verification step of the schema on staging, and ensure it matches expectations.

  `  This is just a verification step of the schema on staging, and ensure it matches expectations.

    CREATE TABLE "absences" (
        "id" integer NOT NULL,
        "member_id" integer,
        "performance_set_id" integer,
        "date" "date",
        "planned" boolean,
        "sub_found" boolean,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL,
        "deleted_at" timestamp without time zone
    );
    CREATE TABLE "action_logs" (
        "id" integer NOT NULL,
        "member_id" integer,
        "user_id" integer,
        "action" character varying,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL
    );
    CREATE TABLE "ar_internal_metadata" (
        "key" character varying NOT NULL,
        "value" character varying,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL
    );
    CREATE TABLE "audits" (
        "id" integer NOT NULL,
        "auditable_id" integer,
        "auditable_type" character varying,
        "associated_id" integer,
        "associated_type" character varying,
        "user_id" integer,
        "user_type" character varying,
        "username" character varying,
        "action" character varying,
        "audited_changes" "text",
        "version" integer DEFAULT 0,
        "comment" character varying,
        "remote_address" character varying,
        "request_uuid" character varying,
        "created_at" timestamp without time zone
    );
    CREATE TABLE "ensembles" (
        "id" integer NOT NULL,
        "name" character varying,
        "description" character varying,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL,
        "deleted_at" timestamp without time zone
    );
    CREATE TABLE "impressions" (
        "id" integer NOT NULL,
        "impressionable_type" character varying,
        "impressionable_id" integer,
        "user_id" integer,
        "controller_name" character varying,
        "action_name" character varying,
        "view_name" character varying,
        "request_hash" character varying,
        "ip_address" character varying,
        "session_hash" character varying,
        "message" "text",
        "referrer" "text",
        "params" "text",
        "created_at" timestamp without time zone,
        "updated_at" timestamp without time zone
    );
    CREATE TABLE "member_instruments" (
        "id" integer NOT NULL,
        "member_id" integer,
        "instrument" character varying,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL,
        "deleted_at" timestamp without time zone
    );
    CREATE TABLE "member_notes" (
        "id" integer NOT NULL,
        "member_id" integer,
        "user_id" integer,
        "note" character varying,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL,
        "deleted_at" timestamp without time zone
    );
    CREATE TABLE "member_sets" (
        "id" integer NOT NULL,
        "performance_set_id" integer,
        "member_id" integer,
        "set_status" character varying,
        "string" character varying,
        "rotating" boolean,
        "boolean" boolean,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL,
        "deleted_at" timestamp without time zone
    );
    CREATE TABLE "members" (
        "id" integer NOT NULL,
        "first_name" character varying,
        "last_name" character varying,
        "address_1" character varying,
        "address_2" character varying,
        "city" character varying,
        "state" character varying,
        "zip" character varying,
        "phone_1" character varying,
        "phone_1_type" character varying,
        "phone_2" character varying,
        "phone_2_type" character varying,
        "email_1" character varying,
        "email_2" character varying,
        "emergency_name" character varying,
        "emergency_relation" character varying,
        "emergency_phone" character varying,
        "playing_status" character varying,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL,
        "initial_date" timestamp without time zone,
        "waiver_signed" timestamp without time zone,
        "deleted_at" timestamp without time zone
    );
    CREATE TABLE "old_passwords" (
        "id" integer NOT NULL,
        "encrypted_password" character varying NOT NULL,
        "password_archivable_type" character varying NOT NULL,
        "password_archivable_id" integer NOT NULL,
        "created_at" timestamp without time zone
    );
    CREATE TABLE "performance_sets" (
        "id" integer NOT NULL,
        "ensemble_id" integer,
        "start_date" "date",
        "end_date" "date",
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL,
        "name" character varying,
        "deleted_at" timestamp without time zone
    );
    CREATE TABLE "schema_migrations" (
        "version" character varying NOT NULL
    );
    CREATE TABLE "set_member_instruments" (
        "id" integer NOT NULL,
        "performance_set_id" integer,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL,
        "member_set_id" integer,
        "member_instrument_id" integer,
        "deleted_at" timestamp without time zone
    );
    CREATE TABLE "users" (
        "id" integer NOT NULL,
        "email" character varying DEFAULT ''::character varying NOT NULL,
        "encrypted_password" character varying DEFAULT ''::character varying NOT NULL,
        "reset_password_token" character varying,
        "reset_password_sent_at" timestamp without time zone,
        "remember_created_at" timestamp without time zone,
        "sign_in_count" integer DEFAULT 0 NOT NULL,
        "current_sign_in_at" timestamp without time zone,
        "last_sign_in_at" timestamp without time zone,
        "current_sign_in_ip" character varying,
        "last_sign_in_ip" character varying,
        "created_at" timestamp without time zone NOT NULL,
        "updated_at" timestamp without time zone NOT NULL,
        "confirmation_token" character varying,
        "confirmed_at" timestamp without time zone,
        "confirmation_sent_at" timestamp without time zone,
        "unconfirmed_email" character varying,
        "failed_attempts" integer DEFAULT 0 NOT NULL,
        "unlock_token" character varying,
        "locked_at" timestamp without time zone,
        "password_changed_at" timestamp without time zone,
        "unique_session_id" character varying(20),
        "last_activity_at" timestamp without time zone,
        "expired_at" timestamp without time zone,
        "paranoid_verification_code" character varying,
        "paranoid_verification_attempt" integer DEFAULT 0,
        "paranoid_verified_at" timestamp without time zone,
        "deleted_at" timestamp without time zone
    );
`pt" integer DEFAULT 0,
    "paranoid_verified_at" timestamp without time zone,
    "deleted_at" timestamp without time zone
);
