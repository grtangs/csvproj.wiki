p_id,person_id
p_last_name,person_last_name
p_first_name,person_first_name
p_middle_name,person_middle_name
p_phone,person_phone

person_id,person_last_name,person_first_name,person_middle_name,person_phone
1,smith1,john1,holder1,1111111111
2,smith2,john2,holder2,2222222222
3,smith3,john3,holder3,3333333333
4,smith4,john4,holder4,4444444444
5,smith5,john5,holder5,5555555555
6,smith6,john6,holder6,6666666666
7,smith7,john7,holder7,7777777777
8,smith8,john8,holder8,8888888888
9,smith9,john9,holder9,9999999999
10,smith10,john10,holder10,1010101010
11,smith11,john11,holder11,1111111111

p_id,p_last_name,p_first_name,address,p_middle_name,marital_status,p_phone,extra info
1,smith1,john1,,holder1,,1111111111,
2,smith2,john2,,holder2,,2222222222,
3,smith3,john3,,holder3,,3333333333,
4,xxxxx4,yyyyy4,,zzzzz4,,4444444444,
5,smith5,john5,,holder5,,5555555555,
6,smith6,john6,,holder6,,6666666666,
7,smith7,xxxx7,,holder7,,xxxxxxxxx7,
8,smith8,john8,,xxxxxx8,,8888888888,
9,smith9,john9,,holder9,,9999999999,
10,smith10,john10,,holder10,,1010101010,
11,smith11,john11,,holder11,,1111111111,
12,smith12,john12,,holder12,,1212121212,

package local.utilities;

import java.io.BufferedReader;
import java.io.File;
import java.io.FileNotFoundException;
import java.io.FileReader;
import java.io.IOException;
import java.io.Reader;
import java.lang.reflect.InvocationTargetException;
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Map.Entry;
import java.util.Scanner;

import org.apache.commons.collections.ListUtils;

public class FileUtil3 {
	public static void main(String[] args) throws Exception {

		// Map1 Mapping sheet
		Map<String, String> mapping = getCsvMap(MAPPING_FILE);
		System.out.println("#### Mapping Key Values:: " + mapping);
		for (String keys : mapping.keySet()) {
			String key = keys.toString();
			String value = mapping.get(key).toString();
			System.out.println(key + " " + value);
		}

		// Map2 Prod sheet/Actual sheet
		Map<String, Map<String, String>> actMap = getCsvAsMap(PROD_FILE, "Trn_id");
		System.out.println("#### actMap:: " + actMap + "\n");

		for (String keys : actMap.keySet()) {
			String key = keys.toString();
			String value = actMap.get(key).toString();
			System.out.println(key + " " + value);
		}

		// Map3 Legacy sheet/Expected sheet
		Map<String, Map<String, String>> expMap = getCsvAsMap(LEGACY_FILE, "Trn_id");
		System.out.println("#### expMap:: " + expMap + "\n");
		for (String keys : expMap.keySet()) {
			String key = keys.toString();
			String value = expMap.get(key).toString();
			System.out.println(key + " " + value);
		}

		System.out.println("#################START#################");
		int recordCount = 0;
		for (Entry<String, Map<String, String>> entry : actMap.entrySet()) {
			Map<String, String> actMapVal = entry.getValue();
			System.out.println("Key : " + entry.getKey() + " Value : " + entry.getValue());
			Map<String, String> expMapVal = expMap.get(entry.getKey());
			System.out.println("##expMapVal=" + expMapVal);
			int passColCounter = 0;
			int failColCounter = 0;
			recordCount++;
			for (String key : mapping.keySet()) {
				System.out.println("Key : " + key.toString() + " Value : " + mapping.get(key));
				String orgKey = key.toString();
				String newKey = mapping.get(key);
				System.out.println("#orgKey=" + orgKey + " #newKey=" + newKey);
				if (actMapVal.get(orgKey).equalsIgnoreCase(expMapVal.get(newKey))) {
					System.out.println("#Value Match#");
					System.out.println("actMapVal:" + actMapVal.get(orgKey) + " expMapVal:" + expMapVal.get(newKey));
					passColCounter++;
				} else {
					System.out.println("#Value Not Match#");
					System.out.println("actMapVal:" + actMapVal.get(orgKey) + " expMapVal:" + expMapVal.get(newKey));
					failColCounter++;
				}
			}
			System.out.println("recordCount=" + recordCount + " #passColCounter=" + passColCounter + " failColCounter="
					+ failColCounter);
		}
		System.out.println("#################END#################");
	}

	private static String MAPPING_FILE = "C:\\Users\\GuptaAg\\eclipse-workspace\\csvreconpro\\src\\main\\java\\local\\utilities\\Mapping.csv";
	private static String LEGACY_FILE = "C:\\Users\\GuptaAg\\eclipse-workspace\\csvreconpro\\src\\main\\java\\local\\utilities\\LegacyFile2.csv";
	private static String PROD_FILE = "C:\\Users\\GuptaAg\\eclipse-workspace\\csvreconpro\\src\\main\\java\\local\\utilities\\ProdFile2.csv";

	public static Map<String, String> getCsvMap(String csvFilePath) throws IOException {
		Map<String, String> result = new LinkedHashMap<>();

		BufferedReader b = new BufferedReader(new FileReader(csvFilePath));
		String line = null;
		while ((line = b.readLine()) != null) {
			String[] parts = line.split(","); // Split line `,` as delimeter
			String key = parts[0]; // This is person_id
			String value = parts[1]; // This is p_id
			if (result.get(key) == null) {
				result.put(key, value);
			} else {
				result.put(key, result.get(key) + value); // There's already a value here, add it with new value
			}

		}
		return result;
	}

	// Get CSV as Map using Primary key
	public static Map<String, Map<String, String>> getCsvAsMap(String csvFilePath, String keyName) {
		Map<String, Map<String, String>> transactionRecords = new LinkedHashMap<>();
		int recordCounter = 0;
		try (Scanner scanner = new Scanner(new File(csvFilePath))) {
			String colNames = scanner.nextLine();
			String[] arrColName = colNames.split(",", -1);
			int columnCount = arrColName.length;
			while (scanner.hasNext()) {
				String colValues = scanner.nextLine();
				String[] arrColValue = colValues.split(",", -1);
				Map<String, String> fileRecord = new LinkedHashMap<>();
				String mapKey = "";
				for (int i = 0; i < columnCount; i++) {
					String columnName = arrColName[i];
//                    System.out.println("******columnName******: "+ columnName);
//                    System.out.println("******keyName******: "+ keyName);
					if (columnName.equalsIgnoreCase(keyName))
						mapKey = arrColValue[i];
//                    System.out.println("******mapKey******: "+ mapKey);
					fileRecord.put(columnName, arrColValue[i]);
//                    System.out.println("******columnName******: "+ columnName);
				}
				if (keyName.equalsIgnoreCase("DEFAULT") || mapKey.equalsIgnoreCase("")) {
					transactionRecords.put(String.valueOf(recordCounter), fileRecord);
					recordCounter++;
//                    System.out.println("******recordCounter******: "+ recordCounter);
				} else
					transactionRecords.put(mapKey, fileRecord);
			}
		} catch (Exception ex) {
			ex.printStackTrace();
		}
		return transactionRecords;
	}
}
