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
import java.util.Scanner;

import org.apache.commons.collections.ListUtils;

import com.opencsv.bean.CsvToBean;
import com.opencsv.bean.CsvToBeanBuilder;
import local.dto.PersonLegacy;
import local.dto.PersonProd;

public class FileUtil2 {
	public static void main(String[] args) throws Exception {

		//Map1 Mapping sheet
		Map<String, String> mapping = getCsvMap(MAPPING_FILE);
		System.out.println("#### Mapping Key Values:: " + mapping);
		for (String keys: mapping.keySet()) {
		    String key = keys.toString();
		    String value = mapping.get(key).toString();
		    System.out.println(key + " " + value);
		}
		
		//Map2 Prod sheet/Actual sheet
		Map<String, Map<String, String>> actMap = getCsvAsMap(PROD_FILE, "Trn_id");
		System.out.println("#### actMap:: " + actMap +"\n");
		
		for (String keys: actMap.keySet()) {
		    String key = keys.toString();
		    String value = actMap.get(key).toString();
		    System.out.println(key + " " + value);
		}
		
		
		//Map3 Legacy sheet/Expected sheet
		Map<String, Map<String, String>> expMap = getCsvAsMap(LEGACY_FILE, "Trn_id");
		System.out.println("#### expMap:: " + expMap +"\n");
		for (String keys: expMap.keySet()) {
		    String key = keys.toString();
		    String value = expMap.get(key).toString();
		    System.out.println(key + " " + value);
		}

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
